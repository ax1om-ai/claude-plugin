---
name: ax1om-scoring-workflow
description: Run the ax1om scoring pipeline end to end, in the order the server expects. Assess fit, generate the scrub spec, lint and upload the CSV, create and train a scoring model, read the readout and validation, then score records. Use when the user wants to build or evaluate a lead or account scoring model on CRM or CSV data, train an ax1om model, check whether a model is any good, or rank leads and accounts by conversion likelihood.
---

# The ax1om scoring workflow

Run this in order. Each step produces the input the next one needs, and the
early steps exist so that no file is uploaded before its columns have been
checked against the scrub rules.

If ax1om is not connected yet, or you do not know which credential you hold, run
the `ax1om-onboarding` skill first.

The tool reference at `https://ax1om.ai/docs/mcp` is canonical. If it disagrees
with this skill, it wins.

## Step 0 · The division of labor

You reason, plan and decide what to do. ax1om predicts. Do not write a
conversion likelihood yourself, and do not present an ax1om score as your own
reasoning.

## Step 1 · Decide where to start

**A workspace that already has connections or models:** call
`inspect_workspace`, then `list_models` and `list_connections`. If a suitable
model is already trained, skip to Step 7. If a connection already holds the data
(a Salesforce, HubSpot or demo connection, or an earlier CSV upload), skip to
Step 5 with its `connection_id`. `describe_connection` shows the columns a
connection holds, so you never have to send a guessed column name to find out.

**A new workspace:** call `assess_fit` with the operator's four answers before
you ask for a single file: `conversion_outcome_defined`, `conversion_count`,
`months_of_history` and `crm_exports_csv`. It returns `fit`,
`fit_with_caveats` or `not_yet`. A first model trains on as few as 50
conversions.

**Relay a `not_yet` plainly and stop.** It is a correct answer. Report the next
steps it gave. Do not propose loosening the conversion definition or padding the
history to get past it. On `fit_with_caveats`, name the caveats before going on.

## Step 2 · `generate_export_spec` · get the scrub rules

Pass `crm` (`salesforce`, `hubspot` or `csv`) and the `objects` to export. It
returns which columns may leave the org and which never may, how to derive the
email domain, and how to build the conversion label.

Ask the operator where the data lives before you call it. Pass `warehouse` as
`snowflake` or `databricks` and you get a commented SQL scrub template instead
of spreadsheet steps, so the scrub runs where the data lives.

If a security reviewer wants the rules themselves, call `safe_export_policy`. It
returns the keep and drop tables in full. Offer it before you are asked.

**The scrub is not decoration.** Record ids are hashed so returned scores still
join back to the CRM. Email addresses are reduced to the domain. Dates are
truncated to the calendar day. Do not work around any of it, and do not offer to.

## Step 3 · `validate_csv` · lint before every upload

Pass the header row as `headers`, and optionally a few `sample_values` per
column. It checks them against the drop rules and proposes a column mapping for
what is left. The verdict is `ready`, `incomplete` or `do_not_upload`.

Everything you pass is sent to the ax1om server. Pass only scrubbed or synthetic
`sample_values`, never raw customer values.

It never repeats back a value it flagged, so do not ask it to show you one. Fix
what it flags and run it again. Do not upload a file that has not passed.

## Step 4 · Upload the scrubbed file

Uploading is the first step that sends the operator's file to ax1om. Confirm
with them first. Ask the operator whose records the file holds and pass
`data_origin`: `own_data` for an export from their own systems, `sample_data`
for sample, public or test data. Never infer it from the file.

**For a file on disk, use `request_upload`.** Pass `name`, `object_role`,
`data_origin` and `size_bytes`, the file's exact size in bytes. It returns an
`import_id`, a ready-made `curl_example` and the per-file ceiling as
`max_bytes`. Substitute the real file path into `curl_example` and run it within
15 minutes. It is a command on your host, so expect your host to ask the
operator to approve it. Then call `finalize_upload` with the `import_id`. The
file goes straight to ax1om's storage and never travels through the
conversation.

`upload_csv` with `content` suits a small file only (10 MiB at most), and
`source_url` suits a caller with no shell. Its `file_path` reads the machine
running the server, which is not your machine on the hosted server.

Either way the result returns the column metadata ax1om read and the
`connection_id` of the CSV workspace the upload feeds. Read the metadata back and
confirm it matches what you expected.

## Step 5 · `create_scoring_model` · define the outcome

Pass `name` and the `connection_id`.

- **CRM or demo connection:** pick a `template`: `customer_score` (the default,
  which leads become customers), `opportunity_score`, `meeting_score` or
  `pipeline_score`.
- **Uploaded CSV:** the templates bind CRM fields a CSV does not have. Bind the
  outcome to the file's own columns with `success_field`, plus
  `success_operator` and `success_value` for a flag or status column, and
  `success_date_field` for the date the label anchors on.

Field selection is optional. Use `exclude_fields` or `fields` to rebuild a model
without suspect columns, and `created_date_field` to name the record's created
date. The new model is assigned to its score but not activated. Activation is the
operator's step, never yours.

## Step 6 · `train_model` · start the run

Pass the `model_id`. Training is asynchronous and counts against the operator's
monthly allowance, so confirm first. Do not wait on the call: poll
`get_model_results` every 15 to 30 seconds and read the progress. Tell the
operator a run is in flight rather than going quiet. If the run failed,
`get_model_results` reports why as `last_error`.

## Step 7 · Read the result honestly

Read all three before you say anything about the model.

**`get_model_results`** gives the model's state and raw training metadata. A
model's status is a workflow state, not a quality verdict: read
`warning_count` and `status_caveat` beside it.

**`get_readout`** gives the model-quality readout: the outcome in plain words,
AUC named and explained, lift in the top band, what it trained on, the factors
that drove the score, and the Feature Stability Score. Metrics the model does not
have are reported as unavailable. Pass "unavailable" through as "unavailable"
and never substitute an estimate. There is no PDF export of the readout; do not
offer one. `explain_model` gives the same factors with what changed since the
previous run.

**`check_validation`** reports how scored records actually performed: outcomes
by score band for predictions that have matured, with the counts behind every
band. Predictions younger than `maturity_days` (30 by default) are counted and
held out of the rates.

Read two fields. `verdict` is the readout's answer: `no_predictions_yet` before
anything has been scored, `too_early_to_grade` while scored predictions are
still maturing, `graded` once matured outcomes carry rates. `validation.state`
is the one-line state every act point carries: `passed`, `failed` (with the
failing gate named) or `too_early_to_grade`, which is also what it reads before
anything has been scored. Two more values are not verdicts on the model:
`unresolved` means ax1om could not read its own ledger, and says nothing about
the model, so retry later and never report it as a failure; `not_applicable`
means the model is not of a family these gates grade, such as a timing model.

**Read `check_validation` before you tell anyone the model is working.** Early in
a trial nothing has matured, and that is the normal state, not a bad model. It
is also not proof of a good one. Say so plainly.

## Step 8 · `score_records` · live scoring

Pass the `model_id` and up to 1000 `records` per request. Scoring counts against
the operator's monthly allowance. Each response also carries the model's
validation state, so you see it at the moment you act.

Set `explain` to true and each score comes back with the top reasons behind it,
which lets you explain a prioritization instead of asserting it. Default to
`explain: true` unless the operator is scoring in bulk and has said they do not
need reasons.

### Read the number correctly

The score is a **0-100 ranking of conversion likelihood**. It is not a
percentage chance of converting, and the per-record factors do not sum to it.

- Say: "ranks near the top on conversion likelihood".
- Never say: "87% likely to convert".
- Never describe the score as a chance, odds or a percentage.

This is the most common way to misreport an ax1om score. Check your sentence
before you send it.

### `test_webhook`

Posts one sample record to the inbound webhook endpoint and returns the exact
flat response a receiver gets: score, tier, percentile, conversion likelihood
and the top reasons. Use a test key (`ax1m_sk_test_...`) so it counts against the
separate test allowance. ax1om does not deliver outbound webhooks to a URL you
supply.

## Credentials at a glance

An API key (`ax1m_sk_...`) authorizes live scoring only: `score_records` and
`test_webhook`. Uploading, creating, training and reading models need the
browser sign-in, an org agent key or an app session, with the scope for the
step: upload data, train models, read model results, or score records. A refusal
names what is missing; relay it as written.

## Beyond lead scoring

The same surface also builds other model families. `recommend_model` routes a
population or a plain-language intent to the right family. Customer health
(`create_health_model`), opportunity forecasting (`create_forecasting_model`)
and timing (`create_timing_model`) each have their own constructor. Training the
timing model (`train_timing_model`) also counts against the monthly allowance.
This skill covers the scoring family only; read those tools' descriptions before
running them.

## What the operator has to do

Ask, then wait. You must not do these.

- Approve each upload, which sends their data to ax1om, and each training run
  and live scoring call, which count against their monthly allowance.
- Activate a model.
- Decide what to do with a score. Scores are advisory. Nothing routes, sends or
  changes a record because you read a number.

## Reference

- MCP tool reference: `https://ax1om.ai/docs/mcp`
- Scoring API reference: `https://ax1om.ai/docs/api`
- Plans and allowances: `https://ax1om.ai/pricing`
- Support: `support@ax1om.ai` · `https://ax1om.ai/support`
