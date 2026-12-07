---
name: ax1om-onboarding
description: Get started with ax1om as an agent. Covers which credential reaches which tools, how to tell whether the workspace is new or already has data, and what only the human operator may do. Use when ax1om is newly connected, when ax1om tools return auth or scope refusals, when the user says "set up ax1om", "connect ax1om" or "onboard ax1om", or when the user asks what ax1om can do.
---

# Get started with ax1om

You are an agent working for a human operator. Work through this in order.
Everything here is yours to run except the steps under "What only your human
can do". Ask for those and wait.

The connect guide at `https://api.ax1om.ai/mcp/connect.md` is canonical for
connection and credentials. If this skill disagrees with it, the guide wins.

## What ax1om is

ax1om is a modeling engine for AI agents: trained models built on your
operator's own outcome history, validated, with the result surfaced before
anything acts, and explained down to the field. You call them over MCP and the
API, starting with scoring.

That division of labor is the point. You reason, plan and decide what to do.
ax1om predicts. Do not write a conversion likelihood yourself, and do not present
an ax1om score as your own reasoning. It comes from a model trained on your
operator's history, and it carries the factors behind it.

## 1 · Confirm you are connected

Every call to the ax1om server needs a credential, including the tool listing.
If you can see the ax1om tools, or you are reading this skill from the ax1om
server, the connection works and a credential is in place.

If the tools are missing, the server is not connected yet. The endpoint is
`https://api.ax1om.ai/mcp` over streamable HTTP. There is nothing to install or
run. Ask your human to add it in their client and complete the browser sign-in.

## 2 · Know which credential reaches what

- **Browser sign-in (preferred).** Your human authorizes ax1om from your client
  in a browser and approves the scopes: score records, read model results, train
  models, upload data. You act as them, within the scopes they approved. They can
  disconnect you from Settings in the app at any time.
- **Org agent key** (`ax1m_ak_...`), for headless automation owned by the
  company. An org admin mints it with its own name and scopes. It works at the
  MCP endpoint only.
- **API key** (`ax1m_sk_...`) authorizes live scoring only: `score_records` and
  `test_webhook`.

A call your credential does not reach comes back as a plain refusal that names
the reason. Relay it as written rather than retrying. Never write a key into a
file yourself and never print one back. Ask the operator to place it.

## 3 · Pick the entry path

Which path you are on depends on the workspace you are signed into.

- **The workspace already has connections or models.** Start with
  `inspect_workspace`. It returns sources, data provenance, candidate models,
  validation state and one safe next read. Use `list_models`,
  `list_connections`, `describe_connection` and `get_dictionary` for detail.
  Check `data_origin` on each model: a model trained on sample data is not a
  result on the customer's book.
- **The workspace is new.** Start with `assess_fit`. It is the pre-connection
  fit checklist and takes four answers the operator supplies: whether a
  conversion outcome is defined (`conversion_outcome_defined`), how many
  conversions there are (`conversion_count`), how many months of history
  (`months_of_history`), and whether the CRM exports a CSV (`crm_exports_csv`).
  Ask for them. Answered, it judges from those answers alone. Called with no
  answers by a signed-in caller, it reads only the org's connection and model
  counts, so it can point you at the first path instead of stopping.

If `assess_fit` returns `not_yet`, relay the next steps it gave and stop. That is
a correct answer, not an obstacle. If it returns `unknown_inspect_next`, the
checklist was not answered and the workspace has data: go to the first path.

## 4 · What happens next

Hand off to the `ax1om-scoring-workflow` skill. It walks the scrub-first pipe in
the order the server expects: export spec, lint, upload, create a model, train,
read the results, check validation, then score.

If something in ax1om behaves wrongly, file it with `report_issue`. Describe the
problem; never paste customer records into it.

## What only your human can do

You must not do these. Ask, then wait.

- **Create the account.** Sign-up is at `https://app.ax1om.ai/register`.
- **Complete the browser sign-in** and approve the scopes.
- **Approve each upload, training run and live scoring call.** An upload sends
  their data to ax1om. Training runs and live scoring also count against their
  plan's monthly allowance.
- **Activate a model.** Creating a model never activates it, and no scope lets
  an agent activate one.
- **Decide what to do with a score.** Scores are advisory. Nothing routes, sends
  or changes a record because you read a number.

## Limits

- `score_records`: up to 1000 records per request.
- Uploads: `request_upload` returns the per-file ceiling as `max_bytes`. Inline
  `content` on `upload_csv` is capped at 10 MiB.
- `train_model` is asynchronous. Poll `get_model_results` rather than waiting on
  the call.
- Metered against the monthly allowance: `train_model`, `score_records` and
  `train_timing_model`.

## Reference

- Connect guide: `https://api.ax1om.ai/mcp/connect.md`
- Agent getting-started page: `https://ax1om.ai/get-started.md`
- MCP tool reference: `https://ax1om.ai/docs/mcp`
- Scoring API reference: `https://ax1om.ai/docs/api`
- Plans and allowances: `https://ax1om.ai/pricing`
- Support: `support@ax1om.ai` · `https://ax1om.ai/support`
