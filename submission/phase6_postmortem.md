# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->883<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->255.8<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->34318.6<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->0<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
`terraform apply` recreated the Cloud Run service (`chat-tf`), its dedicated service account and IAM bindings (including the custom BigQuery reader role), the enabled APIs, the two BigQuery datasets (`eurecomgpt_tf` and `eurecomgpt_logs`), the TF-IDF load job, the Cloud Logging sink, the log-based metric, and the 5xx monitoring alert policy. It intentionally did *not* create the GCS artifacts bucket, the Artifact Registry repository/image, or the Firestore database, because those hold persistent data or build artifacts produced outside Terraform. After `terraform destroy`, those stateful resources remain so data and images aren't wiped out.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
During `terraform plan`, `agent-operator` hit a 403 (`Permission 'storage.buckets.get' denied` on `project-5f0f7e8e-f925-4170-8ff-eurecomgpt`). I fixed it by granting `roles/storage.legacyBucketReader` on that bucket. During the first `terraform apply`, it hit 403 errors: `Policy update access denied` on `google_project_iam_member.chat_roles` and `chat_custom_role` (because `roles/resourcemanager.projectIamAdmin` was withheld), plus `artifactregistry.repositories.downloadArtifacts` denied on `eurecomgpt`. I granted `roles/artifactregistry.reader` on the repo and temporarily granted `projectIamAdmin` for the second apply, then revoked it immediately.
<!--/answer-->
---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
Cloud Run scaled up to 3 instances because `main.tf` sets `max_instance_request_concurrency = 5` and caps scaling at `max_instance_count = 3`. With 8 concurrent clients exceeding 5 requests per instance, Cloud Run spun up additional instances until hitting the cap of 3. With the default concurrency of 80, Cloud Run would likely have kept a single instance and queued all requests on it, causing CPU contention and even worse timeouts during `/chat` inference. The 34.3 s p99 latency comes from cold starts (downloading the model) and CPU-bound `/chat` requests blocking queued traffic.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
SELECT
  httpRequest.requestMethod AS method,
  httpRequest.status,
  COUNT(*) AS n
FROM `project-5f0f7e8e-f925-4170-8ff.eurecomgpt_logs.run_googleapis_com_requests*`
WHERE httpRequest.requestMethod = "POST"
GROUP BY method, httpRequest.status
ORDER BY n DESC;

Result row: POST | 200 | 157
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
The **Cloud Run service** (specifically CPU-bound `/chat` inference capped at `max_instance_count = 3`) breaks first — in fact, even at 20 concurrent clients with 1 vCPU it already returned 500 `waiting too long for an available instance` errors. At 1,000× traffic, the **model download at startup** from GCS would also worsen cold starts, and the **BigQuery retrieval query** would hit concurrent query limits. I would spot it first via the `chat-tf: 5xx responses` alert policy and rising `run.googleapis.com/request_latencies` p99. My first change would be to raise `max_instance_count`, bake the model into the container image (or use GPU/Cloud Run GPUs), and move retrieval out of BigQuery into an in-memory or vector index.
<!--/answer-->