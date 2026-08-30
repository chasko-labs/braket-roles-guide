# Amazon Braket IAM Roles — a friendly setup guide

If the Amazon Braket console keeps telling you **"No roles found with sufficient permissions"** even after you made the role — this guide is for you. It happened to us, it confused a whole room of people, and the fix is not obvious.

You do **not** need to be an IAM expert to get through this. Pick the track that matches you:

- **Track A — Console only** (no terminal, click buttons)
- **Track B — CloudShell / CLI** (copy-paste commands, no local setup)
- **Track C — AWS MCP** (you drive an AI agent that calls AWS for you)

All three end in the same place: three green checkmarks on the Braket permissions page.

---

## First: do you even need these roles?

Short answer — probably not for "hello world."

| What you want to do                                     | Roles needed                         |
| ------------------------------------------------------- | ------------------------------------ |
| Run a circuit on a **simulator** (SV1) from your laptop | **none** — you use your own identity |
| Run a circuit on a **QPU** from your laptop             | **none** — you use your own identity |
| Launch a **managed Braket notebook instance** (console) | notebook access role                 |
| Run a **hybrid job** (`AwsQuantumJob`)                  | hybrid jobs execution role           |

If you are following the "Getting Started" workshop and running the Python SDK on your own machine or in CloudShell, you can **skip all of this** and just run circuits. The two roles below only matter for the managed notebook and hybrid-jobs features.

Still want them (or the console is nagging you)? Read on.

---

## The gotcha, in one sentence

> The Braket console's **"Verify existing roles"** button only finds a role if that role lives at the IAM **path `/service-role/`** — not the default path `/`. A role at `/` is invisible to the button even when its name, policy, and trust are all correct.

That's the whole trick. Everything below is just how to create the role at the right path.

Two more traps that cost us time:

1. The notebook role's **name must start with** `AmazonBraketServiceSageMakerNotebook`. That prefix is a real AWS requirement.
2. The hybrid-jobs policy ARN is **top-level**, not under `service-role/`:
   - correct: `arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy`
   - wrong (does not exist): `arn:aws:iam::aws:policy/service-role/AmazonBraketJobsExecutionPolicy`
     The word "service-role" is a **role path**, not part of the **policy** ARN. Different things. Easy to mix up.

---

## The three roles

| Slot           | Role name (suggested)                      | Trusted service           | Managed policy                    |
| -------------- | ------------------------------------------ | ------------------------- | --------------------------------- |
| service-linked | `AWSServiceRoleForAmazonBraket`            | `braket.amazonaws.com`    | (managed by AWS automatically)    |
| notebook       | `AmazonBraketServiceSageMakerNotebookRole` | `sagemaker.amazonaws.com` | `AmazonBraketFullAccess`          |
| hybrid jobs    | `AmazonBraketJobsExecutionRole`            | `braket.amazonaws.com`    | `AmazonBraketJobsExecutionPolicy` |

The **service-linked role** is easy — the console's "Create service-linked role" button just works. This guide focuses on the two that trip people up.

---

## Track A — Console only

Best if you don't want to touch a terminal. But heads up: the IAM console UI is sometimes flaky and throws "Something went wrong." If that happens, jump to Track B (CloudShell) — it dodges the buggy UI.

### A1. Service-linked role

1. Braket console → left menu → **Permissions and settings**
2. Under **Service-linked role**, click **Create service-linked role**
3. Done — it shows "Service-linked role found: AWSServiceRoleForAmazonBraket"

### A2. Notebook access role (the easy console way)

The console has a button that creates this role **at the correct `/service-role/` path automatically** — which is exactly why the button-made role verifies and a hand-made one often doesn't.

1. On the same **Permissions and settings** page
2. Under **Notebook access role**, click **Create default role**
3. Then click **Verify existing roles** → should say "Roles were found with sufficient permissions to create notebooks"

If **Create default role** throws an error (flaky UI day), use Track B instead.

### A3. Hybrid jobs execution role

Same idea:

1. Under **Hybrid jobs execution role**, click **Create default role**
2. Click **Verify existing roles** → should report found

If the button errors out, Track B.

---

## Track B — CloudShell / CLI

This is the most reliable path and needs **zero local setup**. CloudShell already has your console login's credentials.

### B0. Open CloudShell

In the AWS console top bar, click the **CloudShell** icon (looks like a terminal `>_`). A shell opens in your browser, already logged in as you.

> IAM is a **global** service, so region does not matter for creating roles. You can be in any region tab.

### B1. Notebook access role

Copy-paste this whole block into CloudShell:

```bash
cat > notebook-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "sagemaker.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role \
  --role-name AmazonBraketServiceSageMakerNotebookRole \
  --path /service-role/ \
  --assume-role-policy-document file://notebook-trust.json

aws iam attach-role-policy \
  --role-name AmazonBraketServiceSageMakerNotebookRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketFullAccess
```

The `--path /service-role/` line is the magic. Without it the console won't see the role.

### B2. Hybrid jobs execution role

```bash
cat > jobs-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "braket.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role \
  --role-name AmazonBraketJobsExecutionRole \
  --path /service-role/ \
  --assume-role-policy-document file://jobs-trust.json

aws iam attach-role-policy \
  --role-name AmazonBraketJobsExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy
```

### B3. Confirm

```bash
# Should each print an ARN containing /service-role/
aws iam get-role --role-name AmazonBraketServiceSageMakerNotebookRole \
  --query "Role.{Arn:Arn,Path:Path}"
aws iam get-role --role-name AmazonBraketJobsExecutionRole \
  --query "Role.{Arn:Arn,Path:Path}"

# Should each list the right policy
aws iam list-attached-role-policies --role-name AmazonBraketServiceSageMakerNotebookRole \
  --query "AttachedPolicies[].PolicyName"
aws iam list-attached-role-policies --role-name AmazonBraketJobsExecutionRole \
  --query "AttachedPolicies[].PolicyName"
```

Expected output — ARNs look like:

```
arn:aws:iam::123456789012:role/service-role/AmazonBraketServiceSageMakerNotebookRole
arn:aws:iam::123456789012:role/service-role/AmazonBraketJobsExecutionRole
```

(`123456789012` will be your own 12-digit account number.)

Now go back to the Braket **Permissions and settings** page, click **Verify existing roles** under each section — both report **found**.

### "I made the role already but at the wrong path"

IAM can't move a role's path. Delete and recreate:

```bash
# detach policy first, then delete, then recreate with --path /service-role/
aws iam detach-role-policy \
  --role-name AmazonBraketServiceSageMakerNotebookRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketFullAccess
aws iam delete-role --role-name AmazonBraketServiceSageMakerNotebookRole
# ...then run the B1 block again
```

---

## Track C — AWS MCP (drive an AI agent)

If you use an AI coding agent (Kiro CLI, Claude with an MCP server, etc.) wired to the **AWS MCP** (`mcp-proxy-for-aws`), you can have the agent do all of this by asking in plain English. This is how we actually fixed it.

### C1. What the agent needs

The AWS MCP exposes tools like:

- `call_aws` — runs a single `aws ...` CLI command
- `run_script` — runs a small Python script that calls `call_boto3(service, operation, params)`, good for multi-step work

The agent uses your SSO / profile credentials, so make sure you've logged in (`aws sso login` or your org's shortcut) before starting the session.

### C2. What to say to the agent

Plain-English prompt that works:

> Create the two Amazon Braket IAM roles the console wants, in account `<your account id>` us-east-1, using the AWS MCP. Create both at IAM path `/service-role/` so the Braket console "Verify existing roles" button finds them. Notebook role: name starts with `AmazonBraketServiceSageMakerNotebook`, trust `sagemaker.amazonaws.com`, attach `AmazonBraketFullAccess`. Hybrid-jobs role: `AmazonBraketJobsExecutionRole`, trust `braket.amazonaws.com`, attach `AmazonBraketJobsExecutionPolicy`. Read the roles back to confirm the path and attached policy.

### C3. What the agent runs under the hood

Single-command style (`call_aws`):

```
call_aws("aws iam create-role --role-name AmazonBraketServiceSageMakerNotebookRole --path /service-role/ --assume-role-policy-document file://notebook-trust.json")
call_aws("aws iam attach-role-policy --role-name AmazonBraketServiceSageMakerNotebookRole --policy-arn arn:aws:iam::aws:policy/AmazonBraketFullAccess")
```

Or scripted (`run_script`, calls boto3 directly):

```python
notebook_trust = {
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Principal": {"Service": "sagemaker.amazonaws.com"},
        "Action": "sts:AssumeRole",
    }],
}

call_boto3("iam", "create_role", {
    "RoleName": "AmazonBraketServiceSageMakerNotebookRole",
    "Path": "/service-role/",
    "AssumeRolePolicyDocument": __import__("json").dumps(notebook_trust),
})
call_boto3("iam", "attach_role_policy", {
    "RoleName": "AmazonBraketServiceSageMakerNotebookRole",
    "PolicyArn": "arn:aws:iam::aws:policy/AmazonBraketFullAccess",
})

result = call_boto3("iam", "get_role", {"RoleName": "AmazonBraketServiceSageMakerNotebookRole"})
return result
```

### C4. Watch out for (things that bit us)

- The agent may first try `arn:aws:iam::aws:policy/service-role/AmazonBraketJobsExecutionPolicy` — that ARN **does not exist**. The right one is `arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy` (no `service-role/` in the **policy** ARN). Tell it so up front.
- If the agent creates the role at path `/` (forgets `--path /service-role/`), the console won't verify it. Have it delete + recreate at the right path.
- Some AWS MCP proxies report `servicequotas is not yet supported` — that's a proxy limitation, not a permissions problem. Fall back to `aws service-quotas ...` via CloudShell for quota reads.

---

## Verify you're done

Braket console → **Permissions and settings** should show all three:

- Service-linked role found: `AWSServiceRoleForAmazonBraket`
- Roles were found with sufficient permissions to create notebooks
- Roles were found with sufficient permissions to run hybrid jobs

That's it. Go run some qubits.

---

## Common runtime errors (after roles are set)

### `EndpointConnectionError: Could not connect to the endpoint URL: "https://amazon-braket-...s3.amazonaws.com/tasks/<id>/results.json"`

This looks scary and usually shows up **three times in a row**. Breathe — it is almost always **not** a real failure.

Read it closely: it says it could not **connect to the S3 endpoint**. That is a **network** problem on the machine running the SDK (DNS, VPN, proxy, dropped connection), **not** a permissions problem and **not** a Braket problem. If it were IAM you'd see `AccessDenied`; if the bucket were missing you'd see `NoSuchBucket`.

What actually happened: your task **completed**, the `results.json` was **written to S3**, and the SDK just couldn't download it at that moment. The three repeated errors are the SDK's automatic retries all hitting the same momentary gap — one problem, not three.

**Step 1 — confirm the task really finished (it probably did):**

```bash
aws braket get-quantum-task \
  --quantum-task-arn arn:aws:braket:us-east-1:123456789012:quantum-task/<TASK_ID> \
  --region us-east-1 \
  --query "{Status:status,Bucket:outputS3Bucket,Key:outputS3Directory}"
```

If `Status` is `COMPLETED`, the result is safe in S3.

**Step 2 — grab the result directly from S3 (bypasses the SDK):**

```bash
# check it exists
aws s3 ls s3://amazon-braket-us-east-1-123456789012/tasks/<TASK_ID>/ --region us-east-1

# print it
aws s3 cp s3://amazon-braket-us-east-1-123456789012/tasks/<TASK_ID>/results.json - --region us-east-1
```

The interesting part of `results.json` is `measurementProbabilities`, e.g.:

```json
{
  "measurementProbabilities": { "00": 0.585, "11": 0.405, "10": 0.01 },
  "measuredQubits": [0, 1]
}
```

(That example is a Bell state on real hardware — the noise/leakage into `10` is expected on a QPU.)

**Step 3 — re-fetch in the SDK without resubmitting.** You do **not** re-run the circuit. Reload the finished task by ARN and it re-downloads from S3:

```python
from braket.aws import AwsQuantumTask
task = AwsQuantumTask(arn="arn:aws:braket:us-east-1:123456789012:quantum-task/<TASK_ID>")
result = task.result()                     # re-fetches results.json
print(result.measurement_probabilities)
```

**Step 4 — if it keeps happening**, the SDK machine has a real networking issue. Test S3 reachability **from that same machine**:

```bash
curl -I https://amazon-braket-us-east-1-123456789012.s3.amazonaws.com   # any HTTP reply (even 403) means reachable
nslookup amazon-braket-us-east-1-123456789012.s3.amazonaws.com          # should resolve to an IP
```

If those hang or fail to resolve, fix DNS / VPN / proxy on that box — nothing is wrong in AWS. Running from **CloudShell** sidesteps it entirely, since CloudShell has clean AWS network access.

> Key takeaway: `EndpointConnectionError` = "my computer couldn't reach S3 right now," not "my job failed." Check the task status first, pull results from S3 directly, and only chase networking if it repeats.

---

## Quick reference card

```
notebook role
  name:   AmazonBraketServiceSageMakerNotebookRole   (must start with AmazonBraketServiceSageMakerNotebook)
  path:   /service-role/                             (the thing everyone misses)
  trust:  sagemaker.amazonaws.com
  policy: arn:aws:iam::aws:policy/AmazonBraketFullAccess

hybrid jobs role
  name:   AmazonBraketJobsExecutionRole
  path:   /service-role/
  trust:  braket.amazonaws.com
  policy: arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy   (top-level, NOT under service-role/)
```

---

_Not affiliated with AWS. Managed policies referenced are AWS-managed. Account id `123456789012` is a placeholder — substitute your own._
