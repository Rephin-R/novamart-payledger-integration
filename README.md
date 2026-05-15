# NovaMart PayLedger Integration

This repository contains integration examples and documentation for connecting NovaMart billing workflows with the PayLedger reporting API.

NovaMart uses PayLedger to manage billing summaries, invoice tracking, refund reports, and monthly finance exports.

## Purpose

The goal of this repository is to help NovaMart developers understand how to:

- Authenticate with the PayLedger API
- Request billing summaries
- Fetch monthly report metadata
- Export finance reports for internal review

## Repository Contents

- `docs/authentication.md` - API authentication notes
- `docs/reports.md` - Report workflow documentation
- `examples/billing_summary.py` - Sample billing summary request
- `examples/export_report.py` - Sample monthly export request
- `.env.example` - Environment variable template

## Environment Variables

The integration expects the following environment variables:

```env
PAYLEDGER_API_BASE=http://localhost:8080/api/payledger/v1
PAYLEDGER_API_KEY=replace_me
