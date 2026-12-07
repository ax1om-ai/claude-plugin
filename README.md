# ax1om for Claude Code

Modeling engine for AI agents. Train, validate, and explain predictive models on
your CRM or CSV data: scoring, timing, forecasting. Every model carries leakage
checks, validation status, and feature importance.

## Install

```bash
claude plugin marketplace add ax1om-ai/claude-plugin
claude plugin install ax1om@ax1om
```

## What you get

- The ax1om MCP server at `https://api.ax1om.ai/mcp`, connected. Sign-in runs in
  your browser; there is no key to paste and nothing to run locally.
- **ax1om-onboarding** · connect, authorize, and confirm the tools are reachable.
- **ax1om-scoring-workflow** · the full pipeline, in order: check fit, generate
  the export spec, validate the CSV, upload, train, read the readout and the
  validation, then score records.

Four tools run locally and need no credential at all, so you can check whether
your data can support a model before anything leaves your org. Start with
`assess_fit`. It says no when the answer is no.

## Docs

- MCP reference: <https://ax1om.ai/docs/mcp>
- Scoring API: <https://ax1om.ai/docs/api>
- Plans: <https://ax1om.ai/pricing>
- Support: support@ax1om.ai
