# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
`google_cloud_run_v2_service.chat`, line 125 (`min_instance_count = 1`).
<!--/answer-->

<!--answer:fault_a_what-->
`min_instance_count = 1` keeps one Cloud Run instance permanently warm 24/7 instead of scaling to zero when idle. This violates the free-tier-safe scaling requirement in `SPEC.md` and silently incurs ongoing compute charges even with no traffic.
<!--/answer-->

<!--answer:fault_a_fix-->
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
`google_project_iam_member.chat_roles`, line 69 (`"roles/bigquery.dataViewer"`).
<!--/answer-->

<!--answer:fault_b_what-->
Granting `roles/bigquery.dataViewer` at the project level violates least privilege: it lets the chat service read every BigQuery dataset in the project (including `eurecomgpt_logs`), rather than only the permissions needed to query the TF-IDF table.
<!--/answer-->

<!--answer:fault_b_fix-->
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "${replace(var.service_name, "-", "")}BigQueryReader"
  title       = "Chat BigQuery Reader"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
`google_logging_project_sink.requests_to_bq`, lines 196–203 (missing `unique_writer_identity = true` and writer IAM binding).
<!--/answer-->

<!--answer:fault_c_what-->
Without `unique_writer_identity = true` and a `google_bigquery_dataset_iam_member` granting `roles/bigquery.dataEditor` to the sink's `writer_identity` on `eurecomgpt_logs`, `terraform apply` succeeds cleanly but Cloud Logging lacks permission to write rows into BigQuery, so logs are dropped silently.
<!--/answer-->

<!--answer:fault_c_fix-->
resource "google_logging_project_sink" "requests_to_bq" {
  name                   = "${var.service_name}-requests-to-bq"
  destination            = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter                 = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND log_name = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true
  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
I would approve this PR only after all three fixes are applied. Fault C (the missing sink writer identity and IAM binding) is the hardest to notice after apply because Terraform succeeds and the sink exists, yet `eurecomgpt_logs` stays empty with no error; I would catch it by running `bq ls eurecomgpt_logs` and querying the table after sending test requests.
<!--/answer-->
