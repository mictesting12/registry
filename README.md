# BelieversCommon Registry

This repo is the **canonical registry** of members, sponsors, and city hubs.

## Structure
- `members/` → Individual members (`mc-xxxx.json`)
- `sponsors/` → Sponsor organizations (`sp-xxxx.json`)
- `city-hubs/` → City-specific subdirectories and data

## Workflow
Entries are created via GitHub Actions, which:
1. Receive a `repository_dispatch` from `membership-service` or `sponsors-onboarding`.
2. Open a PR with a new JSON entry in the correct folder.
3. Require CODEOWNERS approval before merge.

## Governance
- All entries must conform to the schema in `core-protocol/`.
- Main branch is protected.
