# Demand Gen Uploader

Demand Gen Uploader is a private internal web application for preparing, validating, creating, and managing Google Ads Demand Gen campaigns through the official Google Ads API.

This repository contains public design and security documentation for Google Ads API review. It does not contain the private application source code, credentials, customer data, or production configuration.

## Purpose

The tool helps authorized internal employees and contractors manage repetitive Demand Gen campaign operations across existing Google Ads customer accounts linked to an approved manager account (MCC).

The application:

- synchronizes existing child accounts accessible through the configured MCC;
- imports campaign data from XLSX or CSV;
- manages approved image, logo, and supported video assets;
- creates an immutable account-level plan before any write operation;
- performs local validation and Google Ads API `validate_only` checks;
- creates new campaigns only in `PAUSED` status;
- records Google resource IDs and request IDs;
- tracks asset processing and policy review status;
- requires a separate explicit action before a campaign can be enabled;
- maintains an audit trail and protects against duplicate creation.

## Intended users

Access is limited to authorized internal employees and contractors. The tool is not sold, licensed, or offered as a public or client-facing service.

## Google Ads API use

The requested permissible use is **Ad creation / management**.

Primary service areas include:

- `GoogleAdsService.Search` and `SearchStream`;
- campaign budgets;
- Demand Gen campaigns;
- ad groups;
- image, logo, and supported video assets;
- Demand Gen image multi-asset and video responsive ads;
- supported campaign and ad group criteria;
- policy and processing status reads.

The application does not create Google Ads accounts, manage users, manage billing or payments, automate the Google Ads interface, or use the App Conversion Tracking and Remarketing API.

## Safety controls

- Every new campaign is created in `PAUSED` status.
- Real creation requires successful validation and explicit user confirmation.
- A plan fingerprint prevents unreviewed changes between validation and creation.
- Idempotency keys and reconciliation prevent duplicate resources.
- Transient failures are retried only when an operation is safe to repeat.
- Secrets are encrypted or mounted as server-side secrets.
- Tokens, private keys, passwords, cookies, and authorization headers are never logged.
- Disapproved ads are not automatically resubmitted.
- The tool does not implement cloaking or any mechanism intended to bypass Google policies.

## Documentation

- [Architecture and data flow](docs/ARCHITECTURE.md)
- [Security and policy controls](SECURITY.md)
- [Public tool design PDF](docs/Demand_Gen_Uploader_Public_Design.pdf)

## Distribution

This repository is documentation-only. The application itself is private and used solely for authorized internal advertising operations.

