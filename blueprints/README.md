# Make.com Blueprints

This directory stores sanitized, version-controlled Make.com scenario exports.

## Included Scenarios

| File | Scenario Name | Trigger | Description |
| :--- | :--- | :--- | :--- |
| `mpower-rsvp-luma-sync.blueprint.json` | `MPower - RSVP <-> Luma Sync` | `google-sheets:watchRows` | Deduplicates Luma RSVP rows against native form submissions and merges Column C attendance when needed. |

## Adding More Scenarios

If you expand this repository with companion workflows (such as the upstream Luma → Google Sheets sync), use lowercase kebab-case filenames and run through [`docs/SANITIZATION_LOG.md`](../docs/SANITIZATION_LOG.md) before committing.
