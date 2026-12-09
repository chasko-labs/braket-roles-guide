# Amazon Braket Getting Started — a workshop companion

Contributor rules and the command list: [CONTRIBUTING.md](CONTRIBUTING.md).

A friendly, example-heavy companion for the [Amazon Braket Getting Started](https://skillbuilder.aws/learning-plan/EH35DWGU3R/amazon-braket--knowledge-badge-readiness-path-includes-labs) course. It walks the whole experience: enable Braket, set up permissions, run your first circuit on a simulator and on real quantum hardware, read your results, and — the part everyone forgets — **find and shut down what's still running so you stop paying for it.**

You do not need to be an AWS expert. Every step has copy-paste examples in three flavors:

- **Console** — click buttons, no terminal
- **CloudShell / CLI** — paste commands into the browser terminal, zero local setup
- **AWS MCP** — ask an AI agent in plain English (optional, for agent users)

Account id `123456789012` is a placeholder throughout — substitute your own 12-digit account number.

---

## Table of contents

1. [What Braket is (30 seconds)](#1-what-braket-is)
2. [The workshop path at a glance](#2-the-workshop-path-at-a-glance)
3. [Step 1 — enable Braket](#3-step-1--enable-braket)
4. [Step 2 — permissions and IAM roles](#4-step-2--permissions-and-iam-roles) ← the notorious "no roles found" gotcha lives here
5. [Step 3 — pick a region and device](#5-step-3--pick-a-region-and-device)
6. [Step 4 — run a circuit on a simulator](#6-step-4--run-a-circuit-on-a-simulator)
7. [Step 5 — run on real quantum hardware (QPU)](#7-step-5--run-on-real-quantum-hardware-qpu)
8. [Step 6 — read your results](#8-step-6--read-your-results)
9. [Step 7 — find what's running and shut it down](#9-step-7--find-whats-running-and-shut-it-down) ← do this every session
10. [Troubleshooting](#10-troubleshooting)
11. [Quick reference card](#11-quick-reference-card)

---

## 1. What Braket is

Amazon Braket is AWS's managed quantum computing service. You write a quantum circuit in Python, submit it as a "quantum task," and it runs either on a **simulator** (classical hardware pretending to be a quantum computer — cheap, fast, great for testing) or a real **QPU** (actual quantum hardware from IonQ, QuEra, Rigetti, IQM — costs real money per run). Results land in an S3 bucket in your account.

Golden rule from the pricing docs: **verify on a simulator first, then run on a QPU.** Simulators cost pennies; QPUs charge per shot.

---

## 2. The workshop path at a glance

| step                   | what you do                              | costs money?                      |
| ---------------------- | ---------------------------------------- | --------------------------------- |
| enable Braket          | one-time account setup                   | no                                |
| permissions / roles    | create service-linked + (optional) roles | no                                |
| run on simulator (SV1) | Bell state, ~1000 shots                  | pennies (~$0.004 for 1000 shots)  |
| run on QPU             | same circuit on real hardware            | yes — per shot, check pricing     |
| read results           | pull `results.json` from S3              | no                                |
| **shut down**          | **stop notebook instances, check tasks** | **stops the meter — do not skip** |

---

## 3. Step 1 — enable Braket

**Console:** open the [Braket console](https://console.aws.amazon.com/braket/home), go to **Permissions and settings**, and under **Service-linked role** click **Create service-linked role**. This lets Braket act on your behalf. It's a no-op cost-wise.

**CloudShell / CLI:**

```bash
aws iam create-service-linked-role --aws-service-name braket.amazonaws.com --region us-east-1
# already exists? you'll get an error you can ignore
```

You also accept third-party device terms the first time you use a partner QPU (IonQ, QuEra, etc.) — the console prompts you when you first submit.

---

## 4. Step 2 — permissions and IAM roles

Here's the part that confuses everyone. The Braket permissions page has three role slots:

| slot           | needed for                                 | trusted service           | policy                            |
| -------------- | ------------------------------------------ | ------------------------- | --------------------------------- |
| service-linked | Braket to operate at all                   | `braket.amazonaws.com`    | (auto-managed)                    |
| notebook       | launching a **managed notebook instance**  | `sagemaker.amazonaws.com` | `AmazonBraketFullAccess`          |
| hybrid jobs    | running a **hybrid job** (`AwsQuantumJob`) | `braket.amazonaws.com`    | `AmazonBraketJobsExecutionPolicy` |

**Do you even need the notebook / hybrid-jobs roles?** Often no. If you run the Python SDK **from your laptop or CloudShell under your own login**, you submit tasks as yourself and need neither role. They only matter for the managed notebook feature and hybrid jobs. Skip ahead to [Step 3](#5-step-3--pick-a-region-and-device) if that's you.

### The "No roles found" gotcha

> The console's **"Verify existing roles"** button only finds a role if it lives at the IAM **path `/service-role/`** — not the default path `/`. A role at `/` is invisible even when its name, policy, and trust are all correct.

Two more traps:

1. The notebook role's **name must start with** `AmazonBraketServiceSageMakerNotebook`.
2. The hybrid-jobs policy ARN is **top-level**, not under `service-role/`:
   - correct: `arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy`
   - wrong (does not exist): `arn:aws:iam::aws:policy/service-role/AmazonBraketJobsExecutionPolicy`
     The word "service-role" is a **role path**, not part of a **policy** ARN. Different things.

### Create the roles

**Running a workshop? Paste-all block.** If you're walking a room through this, the fastest path is one CloudShell block that creates both roles at the correct path in a single shot (avoids the flaky console button entirely). Have everyone open CloudShell and paste:

```bash
# both Braket roles at the correct /service-role/ path, one shot
cat > /tmp/nb-trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"sagemaker.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
cat > /tmp/job-trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"braket.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name AmazonBraketServiceSageMakerNotebookRole \
  --path /service-role/ --assume-role-policy-document file:///tmp/nb-trust.json
aws iam attach-role-policy --role-name AmazonBraketServiceSageMakerNotebookRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketFullAccess
aws iam create-role --role-name AmazonBraketJobsExecutionRole \
  --path /service-role/ --assume-role-policy-document file:///tmp/job-trust.json
aws iam attach-role-policy --role-name AmazonBraketJobsExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketJobsExecutionPolicy
echo "done — go click Verify existing roles in the Braket console"
```

Then everyone clicks **Verify existing roles** in the console and moves on. The individual steps below explain each piece if you want to understand what that block does.

**Console (easiest for one person):** on the **Permissions and settings** page, click **Create default role** under Notebook access role and again under Hybrid jobs execution role. The button creates them at the correct `/service-role/` path automatically. Then **Verify existing roles** should report found. If the button throws "Something went wrong" (the IAM console UI is flaky), use CloudShell instead.

> Why the console button fails silently: the "Create default role" and "Verify existing roles" actions run client-side in your browser. When the expected role isn't found at the right path, the create action can error out inside the page script and never reach AWS — so nothing happens and you get a generic "something went wrong." The CLI/CloudShell path sidesteps this entirely. This has been reproduced live by seasoned AWS users, not just new accounts.

**CloudShell / CLI — notebook role:**

```bash
cat > notebook-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "sagemaker.amazonaws.com" }, "Action": "sts:AssumeRole" }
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

**CloudShell / CLI — hybrid jobs role:**

```bash
cat > jobs-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "braket.amazonaws.com" }, "Action": "sts:AssumeRole" }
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

**Confirm** (each ARN should contain `/service-role/`):

```bash
aws iam get-role --role-name AmazonBraketServiceSageMakerNotebookRole --query "Role.{Arn:Arn,Path:Path}"
aws iam get-role --role-name AmazonBraketJobsExecutionRole --query "Role.{Arn:Arn,Path:Path}"
```

**Made it at the wrong path already?** IAM can't move a role. Detach the policy, delete, recreate with `--path /service-role/`:

```bash
aws iam detach-role-policy --role-name AmazonBraketServiceSageMakerNotebookRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonBraketFullAccess
aws iam delete-role --role-name AmazonBraketServiceSageMakerNotebookRole
# then re-run the create block above
```

**AWS MCP (agent users):** tell your agent, in plain English:

> Create the two Braket IAM roles the console wants, in account `<id>` us-east-1, at IAM path `/service-role/`. Notebook role name starts with `AmazonBraketServiceSageMakerNotebook`, trust `sagemaker.amazonaws.com`, attach `AmazonBraketFullAccess`. Hybrid-jobs role `AmazonBraketJobsExecutionRole`, trust `braket.amazonaws.com`, attach `AmazonBraketJobsExecutionPolicy` (top-level ARN, not under service-role/). Read both back to confirm the path.

---

## 5. Step 3 — pick a region and device

Braket devices live in specific regions. For a US-based run, **us-east-1 (N. Virginia)** is the best home — it has the most QPUs and keeps your tasks and spend in one place.

| region        | QPUs there                                          | simulators |
| ------------- | --------------------------------------------------- | ---------- |
| **us-east-1** | IonQ Forte-1, IonQ Forte Enterprise 1, QuEra Aquila | SV1, DM1   |
| us-west-1     | Rigetti Ankaa-3, Rigetti Cepheus-1-108Q             | SV1, DM1   |
| us-west-2     | none (simulators only)                              | SV1, DM1   |

Set your region to match the device. Devices go online/offline, so check status before submitting:

```bash
aws braket search-devices --filters '[]' --region us-east-1 \
  --query "devices[].{Name:deviceName,Status:deviceStatus,Arn:deviceArn}" --output table
```

---

## 6. Step 4 — run a circuit on a simulator

Install the SDK (local or CloudShell):

```bash
pip install amazon-braket-sdk
```

Bell state on the SV1 simulator, with cost tracking:

```python
from braket.aws import AwsDevice
from braket.circuits import Circuit
from braket.tracking import Tracker

circ = Circuit().h(0).cnot(0, 1)                 # entangle two qubits
device = AwsDevice("arn:aws:braket:::device/quantum-simulator/amazon/sv1")

with Tracker() as tracker:
    result = device.run(circ, shots=1000).result()

print(result.measurement_counts)                 # e.g. Counter({'00': 500, '11': 500})
print(tracker.simulator_tasks_cost(), "USD")     # ~0.00375 USD for 1000 shots
```

A clean simulator gives you a near-perfect 50/50 split between `00` and `11` — that's entanglement.

---

## 7. Step 5 — run on real quantum hardware (QPU)

Same circuit, swap the device ARN for a QPU. Real hardware costs per shot, so keep shots modest (e.g. 100–200) for a first run.

```python
device = AwsDevice("arn:aws:braket:us-east-1::device/qpu/ionq/Forte-Enterprise-1")

with Tracker() as tracker:
    task = device.run(circ, shots=200)
    print("task arn:", task.id)                  # save this — you'll need it if retrieval hiccups
    result = task.result()

print(result.measurement_probabilities)
print(tracker.qpu_tasks_cost(), "USD")
```

Optional safety net — a **spending limit** rejects tasks that would exceed a cap:

```bash
# see current limit for a device
aws braket search-spending-limits --region us-east-1 \
  --filters name=deviceArn,operator=EQUAL,values=arn:aws:braket:us-east-1::device/qpu/ionq/Forte-Enterprise-1

# cap spend at 20 USD for that device
aws braket create-spending-limit --region us-east-1 \
  --device-arn arn:aws:braket:us-east-1::device/qpu/ionq/Forte-Enterprise-1 \
  --spending-limit 20
```

**Pick the device with the shortest queue.** QPUs are shared, so tasks wait in line behind other people's jobs. Each device shows a **task queue depth** in the console device page — pick one that's `online` with the lowest depth (0 or 1 means you're next). Queue depth **varies through the day**: a device with depth 1 in the morning can be 1000 by afternoon, and vice versa. If the exact hardware type doesn't matter for your circuit (a Bell state runs on almost anything), just chase the lowest queue. A `COMPLETED` status means it finished — QPU runs can take several minutes depending on the queue.

---

## 8. Step 6 — read your results

Every task writes a `results.json` to a bucket named `amazon-braket-<region>-<account-id>`. If the SDK's `.result()` returned cleanly you already have it. If not (see troubleshooting), pull it straight from S3:

```bash
# find the task's output location
aws braket get-quantum-task --region us-east-1 \
  --quantum-task-arn arn:aws:braket:us-east-1:123456789012:quantum-task/<TASK_ID> \
  --query "{Status:status,Bucket:outputS3Bucket,Key:outputS3Directory}"

# read the result
aws s3 cp s3://amazon-braket-us-east-1-123456789012/tasks/<TASK_ID>/results.json - --region us-east-1
```

A real-hardware Bell state looks like this — note the noise vs. a clean simulator:

```json
{
  "measurementProbabilities": { "00": 0.585, "11": 0.405, "10": 0.01 },
  "measuredQubits": [0, 1]
}
```

The small leakage into `10` is expected QPU noise. That imperfection is the real quantum computer.

---

## 9. Step 7 — find what's running and shut it down

**This is the step the workshop glosses over and the one that costs you money.** Quantum tasks are one-time charges — once done, they cost nothing. But a **managed notebook instance is an EC2-style machine that bills by the hour the entire time it's `InService`, whether you're using it or not.** Leaving one on overnight is the classic surprise charge.

### Find what's running

```bash
# notebook instances — anything InService is billing right now
aws sagemaker list-notebook-instances --region us-east-1 \
  --query "NotebookInstances[].{Name:NotebookInstanceName,Status:NotebookInstanceStatus,Type:InstanceType}" \
  --output table

# any quantum tasks still running or queued? (finished ones cost nothing)
aws braket search-quantum-tasks --region us-east-1 \
  --filters '[{"name":"status","operator":"EQUAL","values":["RUNNING"]}]' \
  --query "quantumTasks[].quantumTaskArn"
aws braket search-quantum-tasks --region us-east-1 \
  --filters '[{"name":"status","operator":"EQUAL","values":["QUEUED"]}]' \
  --query "quantumTasks[].quantumTaskArn"
```

Example output — two notebooks quietly billing:

```
+----------------------+-----------+---------------+
|         Name         |  Status   |     Type      |
+----------------------+-----------+---------------+
| amazon-braket-demo2  | InService | ml.t3.medium  |
| amazon-braket-demo3  | InService | ml.t3.medium  |
+----------------------+-----------+---------------+
```

### Stop vs terminate

- **Stop** — halts compute billing but keeps the instance and your saved work. Start it again later. This is what you want between sessions.
- **Terminate/delete** — removes it entirely. Use when you're truly done. Save your notebooks to a Git repo first (the `/Braket Examples` folder gets overwritten on restart).

### Stop a notebook (recommended between sessions)

```bash
aws sagemaker stop-notebook-instance --notebook-instance-name amazon-braket-demo2 --region us-east-1
aws sagemaker stop-notebook-instance --notebook-instance-name amazon-braket-demo3 --region us-east-1

# confirm they reach Stopped
aws sagemaker list-notebook-instances --region us-east-1 \
  --query "NotebookInstances[].{Name:NotebookInstanceName,Status:NotebookInstanceStatus}" --output table
```

### Delete a notebook (when fully done)

```bash
# must be Stopped first
aws sagemaker delete-notebook-instance --notebook-instance-name amazon-braket-demo2 --region us-east-1
```

### Cancel a running/queued task (if you launched one by mistake)

```bash
aws braket cancel-quantum-task --region us-east-1 \
  --quantum-task-arn arn:aws:braket:us-east-1:123456789012:quantum-task/<TASK_ID>
```

### Enable the inactivity manager

When creating a notebook, turn on the **Notebook inactivity manager** and set an idle timeout. It auto-resets the notebook after idle time so compute charges stop even if you forget. Storage charges continue — deleting the instance stops those too.

### End-of-session checklist

- [ ] no notebook instances in `InService` (stop or delete them)
- [ ] no `RUNNING` or `QUEUED` quantum tasks you didn't intend
- [ ] optionally set an **AWS Budget** alarm so you get emailed if spend creeps up
- [ ] results you care about are pulled from S3 or committed to a repo

---

## 10. Troubleshooting

### Console: "No roles found with sufficient permissions"

The role isn't at path `/service-role/`. See [Step 2](#4-step-2--permissions-and-iam-roles) — recreate with `--path /service-role/`.

### `EndpointConnectionError: Could not connect to the endpoint URL: "https://amazon-braket-...s3.amazonaws.com/tasks/<id>/results.json"`

Looks scary, usually shows up **three times in a row**, and is almost always **not** a real failure. Read it: it couldn't **connect to the S3 endpoint** — that's a **network** problem on the machine running the SDK (DNS, VPN, proxy, dropped connection), not a permissions or Braket problem. If it were IAM you'd see `AccessDenied`; if the bucket were missing, `NoSuchBucket`.

Your task **completed** and the `results.json` **is in S3** — the SDK just couldn't download it that moment. The three repeated lines are automatic retries hitting the same gap: one problem, not three.

1. **Confirm it finished:** `aws braket get-quantum-task --quantum-task-arn ... --query status` → `COMPLETED` means the data is safe.
2. **Pull it from S3 directly** (see [Step 6](#8-step-6--read-your-results)) — bypasses the SDK entirely.
3. **Re-fetch in the SDK without resubmitting** — reload by ARN, it re-downloads:
   ```python
   from braket.aws import AwsQuantumTask
   task = AwsQuantumTask(arn="arn:aws:braket:us-east-1:123456789012:quantum-task/<TASK_ID>")
   print(task.result().measurement_probabilities)
   ```
4. **Keeps happening?** Test S3 reachability from that machine, or just use CloudShell (clean AWS network):
   ```bash
   curl -I https://amazon-braket-us-east-1-123456789012.s3.amazonaws.com   # any HTTP reply = reachable
   nslookup amazon-braket-us-east-1-123456789012.s3.amazonaws.com          # should resolve
   ```

> Key takeaway: `EndpointConnectionError` = "my computer couldn't reach S3 right now," not "my job failed."

### AWS MCP: "servicequotas is not yet supported"

A proxy limitation, not a permissions problem. Read quotas with `aws service-quotas ...` in CloudShell instead.

### Can't find your tasks in the console

The console only shows tasks for the **current region**. Switch the region selector to where you submitted (us-east-1 for IonQ/QuEra, us-west-1 for Rigetti).

---

## 11. Quick reference card

```
regions
  us-east-1  IonQ Forte-1, IonQ Forte Enterprise 1, QuEra Aquila, SV1, DM1
  us-west-1  Rigetti Ankaa-3, Rigetti Cepheus-1-108Q, SV1, DM1

iam roles (only for managed notebook / hybrid jobs)
  notebook:     name starts AmazonBraketServiceSageMakerNotebook | path /service-role/ | sagemaker.amazonaws.com | AmazonBraketFullAccess
  hybrid jobs:  AmazonBraketJobsExecutionRole                     | path /service-role/ | braket.amazonaws.com    | AmazonBraketJobsExecutionPolicy (top-level ARN)

run a circuit
  simulator:  arn:aws:braket:::device/quantum-simulator/amazon/sv1
  qpu:        arn:aws:braket:us-east-1::device/qpu/ionq/Forte-Enterprise-1
  verify on simulator first, then QPU

results bucket
  amazon-braket-<region>-<account-id>/tasks/<task-id>/results.json

shut it down (do every session)
  aws sagemaker list-notebook-instances --region us-east-1 --query "NotebookInstances[].{N:NotebookInstanceName,S:NotebookInstanceStatus}" --output table
  aws sagemaker stop-notebook-instance --notebook-instance-name <name> --region us-east-1
  aws braket search-quantum-tasks --region us-east-1 --filters '[{"name":"status","operator":"EQUAL","values":["RUNNING"]}]'
```

---

_Not affiliated with AWS. Referenced managed policies are AWS-managed. Account id `123456789012` is a placeholder — substitute your own. Verify device availability and current pricing in the [Braket console](https://console.aws.amazon.com/braket/home) and [pricing page](https://aws.amazon.com/braket/pricing/) before running on hardware._
