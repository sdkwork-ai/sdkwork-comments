# sdkwork-comments-app-sdk

Generated app SDK family for sdkwork-comments.

Run `bin/generate-sdk.ps1 -Languages typescript` after materializing OpenAPI inputs.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=a6dfe40e8312b79296b8f5366cc263701a4ffc8461e523f0ab1a93cdf2dcd7b5 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Comments App API |
| SDK family | `sdkwork-comments-app-sdk` |
| SDK owner | `sdkwork-comments` |
| API authority | `sdkwork-comments-app-api` |
| Surface | `app-api` |
| API prefix | `/app/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `SdkworkAppClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `comments.threads` | `retrieve` | `GET /app/v3/api/comments/threads/{threadId}/summary` | dual-token | `comments.threads.retrieve` | Get a comments thread summary. |
| `comments` | `list` | `GET /app/v3/api/comments/threads/{threadId}/comments` | dual-token | `comments.list` | List comments in a thread. |
| `comments` | `create` | `POST /app/v3/api/comments/threads/{threadId}/comments` | dual-token | `comments.create` | Create a comment in a thread. |
| `comments` | `update` | `PATCH /app/v3/api/comments/comments/{commentId}` | dual-token | `comments.update` | Update an existing comment. |
| `comments` | `delete` | `DELETE /app/v3/api/comments/comments/{commentId}` | dual-token | `comments.delete` | Delete an existing comment. |
| `comments.reactions` | `update` | `PUT /app/v3/api/comments/comments/{commentId}/reactions/{reactionType}` | dual-token | `comments.reactions.update` | Create or replace a comment reaction. |
| `comments.reactions` | `delete` | `DELETE /app/v3/api/comments/comments/{commentId}/reactions/{reactionType}` | dual-token | `comments.reactions.delete` | Delete a comment reaction. |
| `engagement.targets` | `retrieve` | `GET /app/v3/api/engagement/targets/{targetKind}/{targetId}/summary` | dual-token | `engagement.targets.retrieve` | Get cross-content engagement summary for a target. |
| `engagement.likes` | `update` | `PUT /app/v3/api/engagement/targets/{targetKind}/{targetId}/likes` | dual-token | `engagement.likes.update` | Like any supported content target. |
| `engagement.likes` | `delete` | `DELETE /app/v3/api/engagement/targets/{targetKind}/{targetId}/likes` | dual-token | `engagement.likes.delete` | Remove a like from any supported content target. |
| `engagement.favorites` | `update` | `PUT /app/v3/api/engagement/targets/{targetKind}/{targetId}/favorites` | dual-token | `engagement.favorites.update` | Favorite any supported content target. |
| `engagement.favorites` | `delete` | `DELETE /app/v3/api/engagement/targets/{targetKind}/{targetId}/favorites` | dual-token | `engagement.favorites.delete` | Remove a favorite from any supported content target. |
| `engagement.visits` | `create` | `POST /app/v3/api/engagement/targets/{targetKind}/{targetId}/visits` | dual-token | `engagement.visits.create` | Record a visit for any supported content target. |
| `engagement.visits` | `list` | `GET /app/v3/api/engagement/visits` | dual-token | `engagement.visits.list` | List the current user's cross-content visit history. |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/comments-app-sdk` | `npm install @sdkwork/comments-app-sdk` | `sdkwork-comments-app-sdk-typescript` | materialized |
| Flutter | `sdkwork_comments_app_sdk_flutter` | `flutter pub add sdkwork_comments_app_sdk_flutter` | `sdkwork-comments-app-sdk-flutter` | materialized |

### Dependency SDKs

No dependency SDKs declared (`sdkDependencies: []`).

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [comments-app-sdk-integration/SKILL.md](skills/comments-app-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-comments-app-sdk-typescript/generated/server-openapi/README.md`, `sdkwork-comments-app-sdk-flutter/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
