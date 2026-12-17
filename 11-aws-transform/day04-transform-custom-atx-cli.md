# ☁️ AWS Transform Custom & the `atx` CLI — AWS Mastery

> **Upgrading one repository from Java 8 is a ticket. Upgrading four hundred is a programme, unless you can write the upgrade down once.**

---

## 📖 Concept

Earlier guides in this section covered the big-ticket workloads: mainframe, VMware, .NET and SQL Server. Most organizations also have a less glamorous problem. They have hundreds of ordinary repositories on old runtimes, old SDKs and old frameworks, and each needs the same change with small local differences. No single one is hard. Together they are the reason Lambda deprecation emails cause panic.

**AWS Transform custom** is aimed at that long tail. It runs an AI agent over a repository to carry out a defined change, builds and tests the result, and fixes what it broke. You drive it with a command-line tool, `atx`, so it fits in a terminal, a container or a pipeline. The central idea is the **transformation definition**, a reusable description of a change. AWS provides managed ones for common cases, such as `AWS/java-version-upgrade`, `AWS/python-version-upgrade`, `AWS/nodejs-version-upgrade` and `AWS/java-aws-sdk-v1-to-v2`. You write your own for everything specific to your company.

In CLI version 2.0 and later, a definition is a folder in the *skills* format: a `SKILL.md` file with the instructions, plus optional `references/` and `scripts/` folders. That makes it something a senior engineer can review in a pull request. You save it as a draft, try it on a few repositories, refine it, then publish it to your account's registry. As it runs, the service also extracts **lessons** from what worked and what did not, and you decide which of those to keep.

The deciding factor in quality is not the agent. It is your **build command**. The agent uses it to find out whether the change worked. Give it `mvn clean verify` with decent test coverage and it has something to check itself against. Give it nothing and you will get code that looks right. Repositories without tests are the ones that need a human, and an assessment run will tell you how many of those you have.

---

## 🏗️ Architecture Snapshot

```
  DEFINE                PILOT                 SCALE               REVIEW

  SKILL.md              3-5 repos             400 repos           lessons
  references/   --->    interactive   --->    headless    --->    archive or
  scripts/              refine draft          -x -t --limit       keep
     |                                            |
     | save-draft / publish                       |
     v                                            v
  +-----------------------+          +--------------------------+
  |  Transformation       |          |  CI runner / container   |
  |  registry (per acct,  |<---------|  atx custom def exec     |
  |  versioned)           |   pull   |   1. read the repo       |
  +-----------------------+          |   2. plan the change     |
                                     |   3. edit the code       |
                                     |   4. run build command   |
                                     |   5. fix, repeat 4       |
                                     +------------+-------------+
                                                  |
                                                  v
                                     branch -> pull request -> human
                                     (the review step is not optional)
```

---

## 💡 Real-World Use Cases

- **Runtime deadlines:** A Lambda runtime is being deprecated and 120 functions use it. One managed transformation runs across all of them, and engineers review pull requests instead of writing them.
- **Modernize, then migrate:** Upgrading to a current JDK *before* containerizing for EKS gives better container awareness and smaller Arm-compatible images, which makes Graviton nodes a realistic target.
- **Company-specific changes:** An internal logging library is replaced across every service. No vendor tool knows that library, but a definition with before-and-after examples does.

---

## 🔧 AWS CLI & Console Examples

### Install and check

```bash
# Needs Node.js 22 or later, and Git
curl -fsSL https://transform-cli.awsstatic.com/install.sh -o install-atx.sh
less install-atx.sh        # read it before you run it
bash install-atx.sh

atx --version
atx update --check
```

### Set the Region and permissions

```bash
export AWS_REGION=ap-south-1
# Without a Region setting, the CLI falls back to us-east-1

aws iam attach-role-policy \
  --role-name atx-runner \
  --policy-arn arn:aws:iam::aws:policy/AWSTransformCustomExecuteTransformations
# Definition authors use AWSTransformCustomManageTransformations instead
```

### See what is available

```bash
atx custom def list
atx custom def list --json > definitions.json
# The Category column separates analysis from remediation
```

### Run a managed upgrade on one repository

```bash
cd orders-service
git switch -c atx/python-3.13     # the directory must be a Git repository

atx custom def exec \
  -n AWS/python-version-upgrade \
  -p . \
  -c "pytest -q" \
  -g "additionalPlanContext=Target Python 3.13. Keep the public API unchanged."

git diff --stat main
```

Run it interactively at first. Watching the plan teaches you more than reading the final diff.

### Write your own definition

```
acme-logging-migration/
  SKILL.md
  references/
    before-after-examples.md
    acme-log-v3-api.md
```

```markdown
---
name: acme-logging-migration
description: Replace acme-log v2 with acme-log v3 in Java services
---

# Goal
Move the service from acme-log v2 to v3 with no change in log output.

# Steps
1. Replace the dependency in pom.xml or build.gradle.
2. Convert LogFactory.get(X.class) to AcmeLog.forClass(X.class).
3. Move MDC keys as described in references/before-after-examples.md.

# Do not
- Change log levels or message text.
- Upgrade any other dependency.

# Done when
- The build passes and no import of com.acme.log.v2 remains.
```

```bash
atx custom def save-draft -n acme-logging-migration \
  --description "acme-log v2 to v3" --sd ./acme-logging-migration

# After a successful pilot
atx custom def publish -n acme-logging-migration \
  --description "acme-log v2 to v3" --sd ./acme-logging-migration \
  --category remediation
```

The "Do not" section earns its place. Without it, a helpful agent tidies up things you never asked about, and the diff becomes impossible to review.

### Run it across many repositories

```bash
#!/usr/bin/env bash
set -uo pipefail
export AWS_REGION=ap-south-1
mkdir -p work logs

while read -r repo; do
  dir="work/$repo"
  git clone -q "git@github.com:example-org/$repo.git" "$dir" || continue
  git -C "$dir" switch -qc atx/acme-log-v3

  if atx custom def exec -n acme-logging-migration \
       -p "$dir" -c "mvn -q clean verify" \
       -x -t --limit 60 < /dev/null > "logs/$repo.log" 2>&1; then
    echo "$repo OK"
  else
    echo "$repo NEEDS_HUMAN"
  fi
done < repos.txt | tee results.txt
```

- `-x` runs without user input and `-t` approves every tool call, so use this pair only in a disposable environment.
- `--limit` caps the agent minutes for each repository, so one difficult codebase cannot use the whole budget.
- `< /dev/null` stops the tool from reading the rest of `repos.txt` as its input, a classic bash loop trap.

### Review what it learned

```bash
atx custom def learnings -n acme-logging-migration
# Add -d to an exec run when you do not want it to contribute lessons
```

### Share a definition with another account

```bash
atx custom def share create -n acme-logging-migration \
  --target 444455556666 --managed-policy Execute
atx custom def share list --outgoing
```

---

## 🔐 Security Best Practices

- **Run headless jobs in a throwaway container:** With `-t`, the agent can run commands without asking. Give it a short-lived role, no production credentials and no write access to the main branch.
- **Separate authors from runners:** CI needs only the execute policy. Publishing a definition changes what runs in every repository, so treat that permission like merge rights.
- **Restrict outbound traffic:** The documented endpoints are `transform-cli.awsstatic.com`, `transform-custom.<region>.api.aws` and `*.s3.amazonaws.com`. Allow those and your package registries, and block the rest.
- **Scan the result as if a stranger wrote it:** Put the pull request through the same SAST, dependency and secret scanning as any other change. A dependency upgrade is also a supply chain change.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Count your organization's oldest regrets before you start
grep -rlE '<(java.version|maven.compiler.source)>(1\.)?[5-8]<' \
  --include=pom.xml work/ | wc -l

# Pick up an argument exactly where you left it
atx --resume
# Conversations can be resumed for up to 30 days, longer than most grudges.

# Inside an interactive session, ask what the chat has cost so far
#   /usage
# It shows agent minutes. A taxi meter for refactoring.
```

---

## ⚠️ Gotchas & Tricky Bits

- **A green build proves only what the tests cover:** With 10% coverage, "build passed" means "it compiles". Write characterization tests around the critical paths *before* the upgrade, and commit them separately.
- **Commit or stash first:** The tool needs a Git repository. If you start with uncommitted changes, you will never separate your edits from the agent's.
- **Drafts expire after 30 days:** A definition that went well in a pilot and was then forgotten over the holidays may be gone. Publish it, and keep the source folder in Git as the real master copy.
- **The publish folder is strict:** It may contain only `SKILL.md`, `references/` and `scripts/`. A stray `.DS_Store` or `README.md` is enough to have it rejected.
- **Two runs are not identical:** This is an AI agent and not a codemod. If you need byte-for-byte repeatable edits, use a tool such as OpenRewrite, or put that logic in the `scripts/` folder.
- **Reviewers become the bottleneck:** Four hundred pull requests in a week overwhelm the people who have to approve them. Plan batches by team capacity, exactly as you would plan migration waves.
- **Pro Tip:** Choose pilot repositories that are *different*, not easy: one clean, one with odd build steps, one nobody has touched in four years. The third one improves your definition more than the other two combined.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → AWS Transform`, then open the AWS Transform web application.
2. **Look for:** Your workspace and the custom transformation jobs. The web application is for tracking large runs, while the work itself happens wherever `atx` runs.
3. **Key point:** The web application needs IAM Identity Center. The CLI does not, and works with ordinary IAM credentials.
4. **Common mistake here:** Being in a different Region from the CLI. If a job or definition seems to be missing, compare the console Region with `AWS_REGION`.
5. **Confirm with CLI:**
   ```bash
   echo "$AWS_REGION"
   aws sts get-caller-identity --query Account --output text
   atx custom def list
   ```

*Commands and Region support checked against the AWS Transform user guide in December 2026. The CLI moves quickly, so trust `atx custom def exec --help` over any blog post, this one included.*

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| AWS Transform for .NET, VMware and mainframe | Purpose-built agents for the workloads that custom is not meant for |
| AWS CodeBuild | A disposable, role-based place to run `atx` without a person watching |
| Amazon EKS | The usual destination once runtimes are current and images are Arm-ready |
| AWS Resource Access Manager | Provides the permissions behind sharing definitions across accounts |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
