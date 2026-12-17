# ☁️ SQS & Kinesis Event Source Mappings — AWS Mastery

> **One bad message in a batch of a hundred should cost you one retry, not a hundred.**

---

## 📖 Concept

People say "SQS triggers Lambda", but SQS does not trigger anything. A queue sits there and waits to be asked. What does the asking is the **event source mapping (ESM)**, a fleet of pollers that the Lambda service runs on your behalf. It reads messages, groups them into batches, invokes your function synchronously, and deletes the messages if the function succeeds. Nearly every strange behaviour in queue-driven Lambda makes sense once you know this middleman exists and has its own settings.

The key difference between the two sources is what happens on failure. **SQS** is a pile of independent tasks. If a batch fails, its messages become visible again after the visibility timeout, and other messages carry on. After enough attempts, the redrive policy moves the bad one to a dead-letter queue. **Kinesis** is an ordered log split into shards. If a batch fails, the ESM keeps retrying *that batch*, and everything behind it in the shard waits. With default settings, it retries until the record expires from the stream. One malformed record can stop a shard for a day or longer. This is the famous poison pill.

Both sources share the same wasteful default: the batch succeeds or fails as a unit. If message 73 out of 100 throws an exception, all 100 are retried, including the 72 that already charged a customer's card. `ReportBatchItemFailures` fixes it by letting your function return the list of items that failed. It needs two changes, one on the ESM and one in your code, and setting only one of them is a very common mistake.

Then comes concurrency. A busy queue can scale your function to over a thousand concurrent executions, all of which open connections to the same small database. `MaximumConcurrency` on the ESM is the right brake, because the pollers simply stop fetching. Reserved concurrency looks similar but works further downstream: the pollers keep fetching, invocations get throttled, the receive count climbs, and healthy messages end up in the DLQ.

---

## 🏗️ Architecture Snapshot

```
  SQS: independent messages

  Producers --> [ orders queue ] <--poll-- +-----------------+
                  |        ^               |  Event source   |
                  |        | visible again |  mapping        |
   5 failures     |        | after timeout |  batch 100      |
                  v        |               |  window 5s      |
              [ orders-dlq ]               |  max conc. 50   |
                                           +--------+--------+
                                                    | sync invoke
                                                    v
                                           +-----------------+
                                           | orders-worker   |
                                           | returns         |
                                           | batchItemFail.. |
                                           +--------+--------+
                                                    v
                                            RDS Proxy -> Aurora


  Kinesis: ordered shards

  shard-1  [r1][r2][r3][BAD][r5][r6]...   <- r5 onwards must wait
                        |
                        +-- bisect batch, retry 3 times, max age 1h
                        +-- then send metadata to the failure queue
                        +-- and continue with r5

  shard-2  [r1][r2][r3][r4]...            <- unaffected
```

---

## 💡 Real-World Use Cases

- **Absorbing a spike:** A flash sale writes 50,000 orders to a queue in a minute. The worker drains them at a steady 50 concurrent executions and the database never notices.
- **Decoupling during a migration:** The old on-premises application writes to SQS over Direct Connect while the new consumer runs in Lambda. During cutover the consumer can be paused, and no message is lost.
- **Ordered event processing:** Clickstream or CDC events are partitioned by customer ID in Kinesis, so events for one customer stay in order while thousands of customers are processed in parallel.

---

## 🔧 AWS CLI & Console Examples

### Queue with a DLQ and the correct visibility timeout

```bash
aws sqs create-queue --queue-name orders-dlq \
  --attributes '{"MessageRetentionPeriod":"1209600"}' --region ap-south-1

aws sqs create-queue --queue-name orders --region ap-south-1 \
  --attributes '{"VisibilityTimeout":"365","RedrivePolicy":"{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:111122223333:orders-dlq\",\"maxReceiveCount\":\"5\"}"}'

# Visibility timeout = 6 x function timeout + batch window
#                    = 6 x 60s + 5s = 365s
# The DLQ keeps messages for 14 days, the maximum.
```

### Map the queue to the function

```bash
aws lambda create-event-source-mapping \
  --function-name orders-worker \
  --event-source-arn arn:aws:sqs:ap-south-1:111122223333:orders \
  --batch-size 100 \
  --maximum-batching-window-in-seconds 5 \
  --function-response-types ReportBatchItemFailures \
  --scaling-config MaximumConcurrency=50
```

A batch size above 10 on a standard queue needs a batching window of at least one second.

### Map a Kinesis stream without creating a poison pill

```bash
aws lambda create-event-source-mapping \
  --function-name clicks \
  --event-source-arn arn:aws:kinesis:ap-south-1:111122223333:stream/clicks \
  --starting-position TRIM_HORIZON \
  --batch-size 500 \
  --parallelization-factor 4 \
  --bisect-batch-on-function-error \
  --maximum-retry-attempts 3 \
  --maximum-record-age-in-seconds 3600 \
  --function-response-types ReportBatchItemFailures \
  --destination-config '{"OnFailure":{"Destination":"arn:aws:sqs:ap-south-1:111122223333:clicks-failures"}}'

# Defaults for retries and record age are both -1, meaning "until it expires".
```

### The handler half of partial batch responses

```python
import json
import logging

log = logging.getLogger()
log.setLevel(logging.INFO)


def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            process(json.loads(record["body"]))
        except Exception:
            log.exception("failed message %s", record["messageId"])
            failures.append({"itemIdentifier": record["messageId"]})
    # An empty list means everything succeeded
    return {"batchItemFailures": failures}


def process(order):
    """Must be idempotent. SQS standard queues deliver AT LEAST once."""
    ...
```

For FIFO queues, stop at the first failure and return that message plus everything after it. Otherwise you break the ordering you are paying for. For Kinesis, return the sequence number of the first failed record.

### Only invoke for messages you care about

```bash
aws lambda update-event-source-mapping \
  --uuid 11111111-2222-3333-4444-555555555555 \
  --filter-criteria '{"Filters":[{"Pattern":"{\"body\":{\"status\":[\"PAID\"]}}"}]}'

# Careful with SQS: messages that do NOT match are deleted from the queue.
```

### Pause, resume and replay

```bash
# Pause consumption during a database cutover. Messages just wait.
aws lambda update-event-source-mapping \
  --uuid 11111111-2222-3333-4444-555555555555 --no-enabled

# Afterwards
aws lambda update-event-source-mapping \
  --uuid 11111111-2222-3333-4444-555555555555 --enabled

# Bug fixed? Send the DLQ back to its source queue, gently
aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:ap-south-1:111122223333:orders-dlq \
  --max-number-of-messages-per-second 10
```

### Terraform

```hcl
resource "aws_lambda_event_source_mapping" "orders" {
  event_source_arn                   = aws_sqs_queue.orders.arn
  function_name                      = aws_lambda_function.worker.arn
  batch_size                         = 100
  maximum_batching_window_in_seconds = 5
  function_response_types            = ["ReportBatchItemFailures"]

  scaling_config {
    maximum_concurrency = 50
  }
}

resource "aws_cloudwatch_metric_alarm" "dlq_not_empty" {
  alarm_name          = "orders-dlq-not-empty"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  dimensions          = { QueueName = "orders-dlq" }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 1
  comparison_operator = "GreaterThanThreshold"
  threshold           = 0
  alarm_actions       = [var.oncall_topic]
}
```

---

## 🔐 Security Best Practices

- **Give the role three SQS actions, on one queue:** `sqs:ReceiveMessage`, `sqs:DeleteMessage` and `sqs:GetQueueAttributes`. The ESM uses the function's *execution role*, so no resource policy is needed on the function.
- **Encrypted queue, extra permission:** With a customer managed KMS key, the execution role also needs `kms:Decrypt`. Without it, the ESM reports an access error while the queue quietly fills up.
- **Treat message bodies as untrusted input:** Validate the schema before using a field in a query or a file path, especially when another account can write to the queue.
- **Protect the DLQ like production data:** It holds full copies of failed messages for up to 14 days, customer details included. Encrypt it and limit who can read it.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Ask the middleman how its day is going
aws lambda list-event-source-mappings --function-name orders-worker \
  --query 'EventSourceMappings[].{Id:UUID,State:State,Last:LastProcessingResult}'
# "No records processed" is the Lambda way of saying "it's quiet in here"

# Count a queue twice and get two different answers
for i in 1 2 3; do
  aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/111122223333/orders \
    --attribute-names ApproximateNumberOfMessages \
    --query Attributes.ApproximateNumberOfMessages --output text
done
# It says "Approximate" in the name. They warned you.

# Find mappings that were disabled "just for a minute"
aws lambda list-event-source-mappings \
  --query 'EventSourceMappings[?State==`Disabled`].[FunctionArn,LastModified]' \
  --output table
```

---

## ⚠️ Gotchas & Tricky Bits

- **An empty queue still costs a little:** The pollers long-poll all the time, and each poll is a billed SQS request. It is small per queue, but noticeable when every developer has fifty queues.
- **Half-configured partial responses do nothing:** If your code returns `batchItemFailures` but the ESM lacks `ReportBatchItemFailures`, Lambda ignores the return value, counts the batch as a success and *deletes the failed messages*. That is silent data loss.
- **Reserved concurrency below the queue's appetite fills the DLQ:** Throttled batches increase the receive count. Use `MaximumConcurrency` (from 2 to 1,000), and keep reserved concurrency at or above it.
- **Maximum concurrency and provisioned mode are mutually exclusive:** Provisioned mode gives dedicated pollers and faster scaling. There, you limit throughput with the maximum number of pollers.
- **The Kinesis failure queue does not contain your record:** An SQS or SNS destination receives metadata with the shard and the sequence numbers. You must fetch the record before the stream's retention runs out. An S3 destination stores the full invocation record.
- **Retrying forever looks like silence:** A stuck shard may produce few obvious errors. Alarm on `IteratorAge`, because a straight line going up is a poison pill.
- **Pro Tip:** Set `maxReceiveCount` to 5 or more. With a value of 1, a single throttle or cold database connection is enough to send a perfectly good message to the DLQ.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → Lambda → Functions → orders-worker → Configuration → Triggers`
2. **Look for:** The SQS trigger. Expand **Details** to see the batch size, window and state.
3. **Key field:** `Report batch item failures` — tick it, and confirm the code returns the list in the same release.
4. **Then set:** `Maximum concurrency` to what your database can handle, not to what Lambda can.
5. **Common mistake here:** Raising the function timeout later without raising the queue's visibility timeout. Messages reappear while they are still being processed, and you get duplicates.
6. **Confirm with CLI:**
   ```bash
   aws lambda get-event-source-mapping \
     --uuid 11111111-2222-3333-4444-555555555555 \
     --query '{Types:FunctionResponseTypes,Scaling:ScalingConfig,State:State}'
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| Amazon SQS | The buffer, the retry engine and the DLQ in one |
| Amazon Kinesis Data Streams | The ordered, replayable alternative when sequence matters |
| Amazon RDS Proxy | Shares database connections among many concurrent workers |
| Amazon EventBridge Pipes | The same polling idea, with filtering and enrichment, and no function needed |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
