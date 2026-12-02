---
name: review
description: Review VaultPeek PRs and local changes for production-readiness risks. Use when asked to review a VaultPeek diff or PR, or before recommending a merge.
---

# Review

Focus review on:

- misleading security or production claims,
- Plaid environment mismatch bugs,
- local data loss risks,
- SwiftUI state bugs,
- broken demo/sandbox/production onboarding,
- untested finance calculations,
- confusing empty/error states,
- docs that no longer match behavior.

Check:

```bash
git diff --check
swift build --target PlaidBar --skip-update --disable-keychain
```

For PRs, inspect CI, Claude/Codex review comments, and mergeability before
recommending merge.
