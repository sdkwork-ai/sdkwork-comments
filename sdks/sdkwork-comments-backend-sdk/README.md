# sdkwork-comments-backend-sdk

Generated backend SDK family for sdkwork-comments.

Run `bin/generate-sdk.ps1 -Languages typescript` after materializing OpenAPI inputs.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=547f88d8fe3760d91c4607d7d8c2652d9040bcfa9c11ae537e37e1f71bb7b111 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Comments Backend API |
| SDK family | `sdkwork-comments-backend-sdk` |
| SDK owner | `sdkwork-comments` |
| API authority | `sdkwork-comments-backend-api` |
| Surface | `backend-api` |
| API prefix | `/backend/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `see generated README` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `comments.threads` | `list` | `GET /backend/v3/api/comments/threads` | dual-token | `comments.threads.list` | List comments threads for backend administration. |
| `comments.threads` | `retrieve` | `GET /backend/v3/api/comments/threads/{threadId}/summary` | dual-token | `comments.threads.retrieve` | Get a backend comments thread summary. |
| `comments` | `list` | `GET /backend/v3/api/comments/threads/{threadId}/comments` | dual-token | `comments.list` | List comments in a thread for backend administration. |
| `comments` | `delete` | `DELETE /backend/v3/api/comments/comments/{commentId}` | dual-token | `comments.delete` | Delete a comment as a backend operator. |
| `comments.moderation.cases` | `list` | `GET /backend/v3/api/comments/moderation/cases` | dual-token | `comments.moderation.cases.list` | List comments moderation cases. |
| `comments.moderation` | `update` | `PATCH /backend/v3/api/comments/comments/{commentId}/moderation` | dual-token | `comments.moderation.update` | Apply a moderation decision to a comment. |
| `engagement.targets` | `retrieve` | `GET /backend/v3/api/engagement/targets/{targetKind}/{targetId}/summary` | dual-token | `engagement.targets.retrieve` | Get backend cross-content engagement summary for a target. |
| `engagement.visits` | `list` | `GET /backend/v3/api/engagement/visits` | dual-token | `engagement.visits.list` | List cross-content visit history for backend inspection. |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/comments-backend-sdk` | `npm install @sdkwork/comments-backend-sdk` | `sdkwork-comments-backend-sdk-typescript` | materialized |

### Dependency SDKs

No dependency SDKs declared (`sdkDependencies: []`).

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [comments-backend-sdk-integration/SKILL.md](skills/comments-backend-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-comments-backend-sdk-typescript/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
