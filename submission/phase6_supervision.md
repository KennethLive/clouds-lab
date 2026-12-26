# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Gemini CLI v0.74.1, running in Google Cloud Shell with per-action approval. The policy defined in `phase-6-capstone/agent/policy.json` is translated into `phase-6-capstone/agent/gemini-settings.json`.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
Service account: `agent-operator@project-5f0f7e8e-f925-4170-8ff.iam.gserviceaccount.com`, impersonated from Cloud Shell (no key file). Granted only the 10 roles required by the stack (`serviceUsageAdmin`, `serviceAccountAdmin`, `serviceAccountUser`, `roleAdmin`, `run.admin`, `bigquery.admin`, `monitoring.editor`, `logging.configWriter`, `logging.admin`, `storage.objectViewer`). Deliberately withheld `roles/resourcemanager.projectIamAdmin` (along with `owner` and `editor`) so the agent cannot modify project-wide IAM policies or escalate its own privileges.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
Comparing `policy.draft.json` against `policy.json`, I fixed the overly permissive defaults that would let the agent modify IAM policies, apply Terraform changes, or run unrestricted commands without asking. Beyond the required fixes, I kept per-action approval (`Allow once`) during editing to review each diff, and I deliberately left read-only commands and unit test runs allowed so the agent could inspect files and verify progress without friction.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | Read `SPEC.md`, `GEMINI.md`, and `phase-6-capstone/terraform/*.tf` | Understand the capstone requirements and existing scaffolding before editing | yes | Read-only inspection; safe and required to plan the work |
| 2 | `python -m pytest phase-6-capstone/tests/test_units.py -p autograder.points -q` | Establish baseline and verify unit tests after edits | yes | Local read-only verification; cannot modify cloud resources |
| 3 | Edit `phase-6-capstone/terraform/main.tf` (custom role & Cloud Run template) | Implement least-privilege BigQuery permissions and free-tier scaling | yes | Approved via `Allow once` to inspect the diff file by file |
| 4 | Repeating/cancelling an edit loop and running `terraform apply` | Attempted to continue modifying files / deploying infrastructure | no | Stopped the session and kept `terraform apply` and IAM fixes manual |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
I refused/cancelled the agent's execution before allowing unsupervised edits or `terraform apply`. If I had said yes, the agent could have applied unreviewed or looping changes to Terraform files or attempted to create/modify live GCP resources before `terraform.tfvars` and IAM permissions were verified.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
During `terraform plan`, `agent-operator` hit a 403 (`Permission 'storage.buckets.get' denied` on `project-5f0f7e8e-f925-4170-8ff-eurecomgpt`), fixed with `roles/storage.legacyBucketReader` on that bucket. During the first `terraform apply`, it hit 403 errors: `googleapi: Error 403: Policy update access denied., forbidden` on `google_project_iam_member.chat_roles` (`roles/datastore.user`, `roles/bigquery.jobUser`) and `google_project_iam_member.chat_custom_role` (`chattfBigQueryReader`), plus `artifactregistry.repositories.downloadArtifacts` denied on `eurecomgpt`. I granted `roles/artifactregistry.reader` on the repo and temporarily granted `roles/resourcemanager.projectIamAdmin` for the ~1-minute second `terraform apply` (which succeeded and deployed `https://chat-tf-htcxmv6nbq-uc.a.run.app`), then immediately revoked `projectIamAdmin`. While holding it, the agent could have granted itself `roles/owner` or added unauthorized external members to the project.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
After the agent edited `main.tf`, I independently ran `python -m pytest phase-6-capstone/tests/test_units.py -p autograder.points -q` (confirmed `25/25`, 6 passed) and installed/ran `/usr/bin/terraform init && validate && plan`. My independent `plan` caught two things the unit tests missed: `terraform.tfvars` still used `my-project-id`, and `agent-operator` lacked `storage.buckets.get` on the artifacts bucket.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I manually installed Terraform, updated `terraform.tfvars` with the real project ID (`project-5f0f7e8e-f925-4170-8ff`), fixed the `storage.legacyBucketReader` IAM binding on the bucket, and kept `terraform apply` manual. I did not delegate IAM grants or live deployments to keep strict control over project permissions.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
- **Unsupervised:** Read-only file inspection, code explanations, and local unit tests (`pytest`). They have zero blast radius and no cloud side effects.
- **With approval:** Editing Terraform files, running `terraform validate`/`plan`, and troubleshooting logs. Human review catches placeholders, loops, and unintended diffs.
- **Never:** Granting project-wide IAM roles (`projectIamAdmin`, `owner`, `editor`), handling API keys, or running unreviewed `terraform apply`/`destroy` on live infrastructure.
<!--/answer-->
