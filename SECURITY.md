# Report a security problem

For the current preview, use **Security → Report a vulnerability** in the affected repository. For cross-component issues use the [main private reporting form](https://github.com/RubrixProject/rubrix/security/advisories/new). The project owner handles triage. If reporting is unavailable, keep details private until the channel is enabled. Never include secrets, keys, private invitations or customer data.

Include the exact version, operating system, affected boundary, minimal non-sensitive reproduction and observed impact. Please coordinate disclosure with the maintainer. Only the current developer preview is targeted for fixes. No response-time guarantee is offered.

Windows is the only implemented process isolation target. Do not run untrusted native code, grant extra MCP permissions or expose an unreviewed host to the internet. A package signature proves key continuity. Confirm the fingerprint independently.
