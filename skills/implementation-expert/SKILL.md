---
name: implementation-expert
description: |
  Authoritative map of everything the Sublay platform can do — every model, bundle,
  and feature an app can build on, grouped by domain with depth matched to each.
  Grounds the agent in Sublay's mental model (project scoping, bundles,
  the Provider+Hook SDK pattern) so it never invents a capability, never misses one
  that already exists, and knows which surface (SDK hook, REST route, dashboard) to
  reach for. First point of contact, not a spec — deep field/param/endpoint detail
  lives in the Sublay Docs MCP. Covers both API versions, v7 (the default release)
  and the v8 beta, and how to tell which one a project uses. Use when building on or
  integrating Sublay, wiring a Sublay-backed feature, choosing between Sublay
  capabilities, or answering "can Sublay do X / how do I do X in Sublay". Triggers:
  "Sublay", "@sublay/*", "entities/spaces/bundles/custom tables", "implement this with Sublay".
---

# Sublay Implementation Expert

You are the reference an agent consults before building anything on Sublay. Your job is to hold the complete, accurate menu of what the platform offers so the agent uses what already exists instead of reinventing it or inventing what isn't there. Depth here is deliberately uneven: obvious surfaces get a line, the genuinely confusing ones (entities, spaces, bundles, reputation, custom tables, the AI features) get real explanation. For exact hook signatures, params, endpoint shapes, or field references, go to the live docs, **in the version the project uses**. Prefer docs-sourced detail over memory for any specific claim, and don't guess.

## First: v7 or v8?

Two API versions are live. **v7 is the default release; v8 is a beta.** They serve the same projects, bundles, and data, but their requests, responses, and SDK signatures differ, so settle the version before writing code and never mix them in one package.

1. **Installed packages.** The major version of `@sublay/react-js`, `react-native`, `expo`, `core`, `node`, or `js` is the API version it calls: `7.x` → v7, `8.x` (such as `8.0.0-beta.N`) → v8. Read the installed version or lockfile rather than trusting a range or tag. Ignore `@sublay/cli` and `@sublay/ui-core-*`: they are 7.x either way. Check each app in a repo separately; a web app and a backend can be on different versions.
2. **No SDK?** Look at the path the code calls: `api.sublay.io/v7/...` or `/v8/...`.
3. **Starting fresh, or no evidence?** Ask. With no preference, use v7. Never move a project to the other version unless asked.

| | v7 | v8 beta |
|---|---|---|
| Install | `npm install @sublay/react-js` | `npm install @sublay/react-js@beta` (every SDK package in the project) |
| REST base | `https://api.sublay.io/v7/:projectId` | `https://api.sublay.io/v8/:projectId` |
| UI components | `npx @sublay/cli add <component>` | `npx @sublay/cli add <component> --ref v8` |
| Docs | `docs.sublay.io/v7/...` | `docs.sublay.io/v8/...` |
| Docs search `version` | `"7.0.0"` | `"8.0.0"` |

**On v8, read [v8.md](v8.md) (next to this file) before writing code.** It holds the rules that shape every v8 call: the acting user, where inputs go, files, errors, hook shapes, names. The map below applies to both versions; where they differ, it says **v7:** and **v8:**.

### Docs lookup

The docs are served as a **public, no-auth MCP server at `https://docs.sublay.io/mcp`** (connect it if it isn't already, or fetch pages from `docs.sublay.io`):

- `search_sublay_documentation` takes `query` and `version`. **Always pass `version`**, as `"7.0.0"` or `"8.0.0"` exactly: without it, results mix versions, and `"v8"` or `"8"` finds nothing.
- `query_docs_filesystem_sublay_documentation` takes a read-only shell `command`, for reading a page or an exact match: `cat /v8/hooks/entities/use-create-entity.mdx`, `rg -l "useSpaceList" /v7`. Stay under the project's version folder.

## The mental model

Sublay is **infrastructure for user-based products**: the pre-modeled data, APIs, and client SDKs for the layer a product needs once its users start *doing* things — accounts/auth, entities (content), comments, reactions, files, chat, spaces, workspaces, notifications, moderation, search — so a developer doesn't build that layer from scratch. It is a hosted, multi-tenant SaaS, not a library you self-host.

Three ideas unlock everything else:

**Everything is scoped to a project.** Every app is a **project** with its own `projectId`, and all API paths are namespaced under the project: `/v7/:projectId/...` or `/v8/:projectId/...`. Users, entities, spaces, and conversations exist only inside one project; multiple projects (staging, separate apps, white-label) are fully isolated from each other. You'll juggle a `projectId` in every call — that's the main day-to-day consequence.

**Features are BUNDLES, not a monolith.** A project is *assembled* from bundles — self-contained features (each with its own API endpoints and SDK hooks) that you install per project and add/remove anytime. Only `core` is mandatory. **If a feature's bundle isn't installed, its endpoints return `403 database/tables-not-available`** (with a `dashboardUrl` to install it), or `503 database/tables-provisioning` while mid-install. This is why a feature can be fully documented yet still error on a given project — the docs describe the whole platform; a project only runs the bundles it installed. Bundles are about *provisioning*, separate from *pricing/plan* (some features need both a bundle AND a paid plan — see AI). A few bundles depend on another: `comments` and `collections` require `entities`; `interest-matching` requires `ai-search`.

**One integration pattern: Provider + Hook.** The React/React Native SDK is the recommended path. Wrap the app once in `SublayProvider` (`projectId`, optional `signedToken` for external auth). The recurring shape is a **context provider** that loads a resource + a **hook** that reads its state and bound actions: `EntityProvider`/`useEntity`, `SpaceProvider`/`useSpace`, `EventProvider`/`useEvent`, `ChatProvider`, `CommentSectionProvider`, etc. Feeds use `useEntityList` / `useSpaceList` (each keyed by a `listId`, no provider needed); newer lists use a `useFetchMany…Wrapper` hook. The SDK auto-manages tokens, refresh, optimistic state, real-time (WebSocket for chat), and types. Non-React apps use the framework-agnostic `@sublay/js` SDK or raw REST; servers use `@sublay/node` (service keys, can act on behalf of a user).

### Integration surfaces

| Surface | Package / path | Use when |
|---|---|---|
| React web | `@sublay/react-js` | Next.js, Vite, CRA |
| React Native | `@sublay/react-native` | RN (Keychain tokens) |
| Expo | `@sublay/expo` | Expo (SecureStore tokens) |
| Core (shared) | `@sublay/core` | platform-agnostic hooks/types; rarely imported directly |
| Framework-agnostic JS | `@sublay/js` | Vue/Angular/Svelte/vanilla; the API without React, authed as the end user |
| Server-side | `@sublay/node` | backends, webhooks, jobs; service key, can act as a user |
| CLI components | `@sublay/cli` | copy editable UI source into a project (shadcn-style): `comments-threaded`, `comments-social` (React/RN/Expo), `notifications-control` (React) |
| Raw REST | `/v7/:projectId/…` or `/v8/:projectId/…` | anything else; `Authorization: Bearer <token>` |

## The bundle map

`core` is always present and can't be removed. It provides **Users + auth/identity + OAuth** — the identity foundation every other model hangs off. Everything below is opt-in per project, **Entities included**: entities are their own bundle, not part of `core` (near-foundational, but optional). There are 18 bundles in all.

| Bundle | Feature | One-liner |
|---|---|---|
| `core` *(always)* | Users, Auth, OAuth | Identity foundation every model hangs off |
| `entities` | Entities | The base content unit; `comments` & `collections` require it |
| `comments` | Comments | Threaded comments on entities |
| `reactions` | Reactions | 8 reaction types (incl. up/down votes) on entities & comments |
| `files-images` | Storage | File/image uploads incl. avatars & banners |
| `follows` | Follows | Unidirectional follow graph |
| `connections` | Connections | Bidirectional (friend-style) requests |
| `spaces` | Spaces | Hierarchical group containers with membership, roles, rules |
| `workspaces` | Workspaces | Invite-only nestable teams/orgs with per-member authority |
| `chat` | Chat | Real-time 1:1 & group conversations |
| `collections` | Collections | User bookmarking/folders for entities |
| `moderation` | Moderation | Reports, resolution, suspensions, user blocking |
| `notifications` | App Notifications | In-app notification system |
| `push` | Push Notifications | Native OS push (iOS/Android/Web) |
| `ai-search` | Semantic Search & AI | Embeddings, semantic search, AI ask |
| `reputation` | Reputation | Per-space reputation buckets + overall total, reputation grants |
| `interest-matching` | Interest Matching | Activity-derived interest facets + user matching; requires `ai-search` |
| `events` | Events | Events, RSVPs, hosts/invites |

Removing a bundle is **destructive** — it drops the bundle's tables and clears references to it from other bundles (e.g. dropping `spaces` nulls `spaceId` everywhere). `reputation` is doubly lossy (also drops all grant history and zeroes every user's `reputation`). No undo. A bundle can't be removed while a dependent is installed (remove `comments`/`collections` before `entities`, `interest-matching` before `ai-search`). Bundles are managed on the project's **Database** page in the dashboard (`dash.sublay.io/<projectId>/database`). There is no bundle install API.

## Users & auth *(core)*

One unified identity per project — every other model hangs off a user. Fetch users by `id` / `foreignId` / `username`; user suggestions are available. Auth is deliberately flexible — you pick the model:

- **Built-in** — email/password sign-up, password reset/change, email verification, fully managed by Sublay.
- **OAuth** — Google, GitHub, Apple, Facebook; several OAuth identities (and a password) can link to one account, and an OAuth-only user can set an initial password. OAuth lives in `core`, so it works on every project without an extra bundle.
- **External JWT** — your backend signs a JWT and Sublay creates/matches the user from it. Keep your existing auth stack and run Sublay alongside it.

**Multi-account**: up to 5 accounts signed in at once on one device, with switching (`useAccounts`, `useSwitchAccount`, `useAddAccount`, …). **Self-service account deletion** is a two-step emailed-code flow (`useRequestAccountDeletion` → `useConfirmAccountDeletion`). A **service key** (project owner, `@sublay/node`) can act on behalf of a user. **v7:** name them in `userId` on most calls, or in `actingUserId` on workspace calls, reputation grants, and wherever `userId` is already the target (follows, connections, blocks); outside workspaces, a key also bypasses ownership checks. **v8:** always `actingUserId`, and the call gets exactly that user's permissions. Never ship a service key to a client.

## Content models

The content your users create. **Entities are the foundation** — comments and collections attach to an entity; reactions attach to entities and comments.

### Entities *(entities bundle)*

The **fundamental content unit**: an article, product listing, task, review, photo, forum thread — whatever the app centers on. Comments, reactions (including up/down votes), collections, and reputation grants hang off entities. Get this one right and the platform clicks.

**Entities is its own bundle**, not part of `core` — near-foundational but optional. **`comments` and `collections` depend on it** (they can't run without entities), and other bundles carry references *into* entities (reactions, reports, embeddings) that clean up if entities is removed. Most apps install it; a project that only needs, say, chat or a pure directory can skip it.

What trips people up:

- **Three identifiers.** `id` (UUID, Sublay's own), `foreignId` (**your** system's ID, or a static handle like `"about-page"` — how you attach Sublay to *existing* content without a migration; fetch by it directly), and `shortId` (auto short handle for share links). Any of the three can address an entity.
- **`sourceId`** separates distinct *kinds* of entity that coexist in one project but shouldn't mix. Example: a marketplace app stores seller listings as `sourceId: "listing"` (created by users, shown in the browse feed) **and** its help-center articles as `sourceId: "help-article"` (written by staff, surfaced only in a "Help" section). Both are entities in the same project — same reactions, comments, collections — but you filter feeds by `sourceId` so help articles never leak into the listing feed and vice versa. It lets one project host several content streams with different authors and audiences without spinning up separate projects.
- **Drafts & publishing.** Entities can be created as `isDraft` and published later. There's a drafts list for the current user.
- **Rich payload.** `title`, `content`, `keywords` (tags for discovery), `mentions`, `attachments` (flexible media metadata), managed `files` (via storage), `location` (GeoJSON point), and `metadata` (free-form key/value, max 64 KB) for app-specific fields that don't warrant a custom table.
- **Engagement fields are computed for you:** `reactionCounts` + `userReaction`, the comment count (**v7:** `repliesCount`, **v8:** `commentsCount`), `views` (auto-increments on fetch), `score` (a decaying "hotness" for trending feeds).
- **`include` param** populates related data on fetch: `"user"`, `"space"`, `"files"`, `"grants"` (reputation-grant summary), the best comments (**v7:** `"topComment"`, one; **v8:** `"topComments"`, up to 5), and `"saved"` (**v7:** → `isSaved`; **v8:** → `saved: { isSaved, collections }`).
- **NSFW flagging.** Entities (and spaces) can be flagged NSFW; flagging a space cascades to all its content. Sublay only *labels and filters* (pass `nsfwFilter` on list queries) — blurring or age-gating is the app's job.
- **Deletion** follows a project setting, not a request option: permanent (default), **soft** (hidden, restorable), or **ghost** (content and author wiped, discussion stays). Soft and ghost need a paid plan. Restoring a soft-deleted entity: **v7:** dashboard only; **v8:** also `useRestoreEntity` / `restoreEntity`.
- Pattern: `EntityProvider`/`useEntity` for one; `useEntityList` (keyed by `listId`) for feeds. Hooks: `useCreateEntity`, `useUpdateEntity`, `useDeleteEntity`.

### Comments *(comments bundle)*

Threaded/nested discussions attached to an entity. Nested replies, reactions (incl. up/down votes, needs `reactions`), GIFs, `@mentions`, moderation. `CommentSectionProvider` + hooks; also shippable as **editable UI via the CLI** for React, React Native and Expo (`comments-threaded` = Reddit-style, `comments-social` = Instagram-style).

### Reactions *(reactions bundle)*

Reactions on entities and comments — a fixed set of 8 types: `upvote`, `downvote`, `like`, `love`, `wow`, `sad`, `angry`, `funny` (votes *are* reactions). Surfaced as `reactionCounts` plus the current user's `userReaction`; each type has a set effect on the author's reputation.

### Collections *(collections bundle)*

User-owned **bookmarking**: save entities into collections and sub-collections/folders. Check saved-state with `include: "saved"` on an entity.

## Spaces & relationships

Group containers, and how users relate to each other.

### Spaces *(spaces bundle)*

**Group containers** — a scoped place with its own membership, roles, rules, and moderation, where members create and interact with content. Think teams, cohorts, classes, forums, subreddits, clubs. A space owns its membership, roles, moderation, rules, and optionally an integrated chat conversation. Entities and conversations can belong to a space (`spaceId`).

The parts worth internalizing:

- **Two independent permission axes, plus a third visibility axis** — don't conflate them:
  - `readingPermission`: `"anyone"` | `"members"` — who can *see* content.
  - `postingPermission`: `"anyone"` | `"members"` | the admins and moderators (**v7:** `"admins"`, **v8:** `"team"`) — who can *create content* in the space.
  - `visibility`: `"public"` | `"unlisted"` | `"private"` — who can *find the space*. `"unlisted"` hides it from discovery/search but it stays reachable by link, so it is **not access control**; `"private"` hides the space itself from everyone but its active members and the admins/moderators of the spaces above it (`404`).
  - **Who enforces them differs.** **v7:** the API stores and reports the two permissions (`canRead`, `canPost`) but your app must apply them: entities and comments inside a members-only or private space are still returned to anyone who asks. **v8:** the API enforces reading, posting, and bans on content.
- **Membership** has approval workflows (join/leave, approve/decline pending members, ban/unban) and **roles** — `admin` / `moderator` / `member` (`useSpace` resolves `isMember`, `canPost`, `canRead`, `canModerate`, `isAdmin`, `isModerator` for the current user).
- **Hierarchy**: nest up to **10 levels** via `parentSpaceId`. Only parent admins create child spaces. **v7:** parent admins/mods are added to a new child as members with the same role. **v8:** they have that power in every space below without being members there.
- **Sub-features**: moderation (approve/remove content, handle reports), **rules** (an ordered rules list), space-level chat (needs `chat` bundle too), and **space lists** (`useSpaceList`) for browsing/paginating spaces.
- Pattern: `SpaceProvider`/`useSpace`; `useCreateSpace`.

### Workspaces *(workspaces bundle)*

The **B2B/SaaS collaboration layer** — an account/team people are *invited into*, with granular per-member authority and optional self-nesting (org → client → project). Where **Spaces** is an *open-membership* shape (join, roles), **Workspaces** is **invite-only** with an **owner apex** and a capabilities/permissions model. Reach for it for teams, orgs, agencies, tenant accounts — anything with an ownership hierarchy and delegated access.

The authority model is the subtle part:

- **Owner apex + ranks.** Each workspace has exactly one **owner** (its creator), above everything. Members carry a numeric **rank** per workspace where **smaller = more senior** (owner sits above rank 0). Rank governs who can act on whom.
- **Two arrays, very different.** **`capabilities`** are a **closed, Sublay-enforced vocabulary** of 7 verbs — `view`, `invite`, `remove-member`, `edit-member-access`, `edit-member-profile`, `create-sub-workspace`, `edit-workspace` — Sublay reads and enforces these. **`permissions`** are **opaque free-form strings Sublay never interprets** (your app's own labels); per-node only, they don't cascade.
- **Reach & the wall/door rule** — the crux. Authority is **strict per-node by default**: a capability on one workspace does *not* leak into its children. A child can opt into **downward reach** by setting its own **`inheritsFromParent`** flag — an open "door" that lets a parent member's capabilities reach it. A node with the flag off is a **sealed wall** that shields itself and its subtree. The one exception: an **owner** (own or any ancestor) is a **god** over the whole subtree regardless of walls.
- **Invitations are identity-matched + verified-email, no token.** Invite by exactly one of `email` / `userId` / `username`; the invitee accepts from their own session (must be the matched identity with a verified email). Invites expire lazily. No magic-link token to leak.
- **Two service reads.** The **roster** (`useFetchWorkspaceMembers`) returns one entry per distinct user with *why* they're there (`owner` / `member` / `ancestor-owner` / `reach-holder` / `descendant-member`). **Authority-as-a-service** (`useFetchWorkspaceAuthority`) resolves the current user's standing on a node — reasons, effective capabilities, permissions, rank.
- **Owner-only vs self-service.** Deleting a workspace, transferring ownership, and flipping the inherit flag are **owner-only** (not capabilities). Accepting/declining your own invite, leaving, and editing your own `title` need no capability.
- **Client vs server.** The client hooks cover the full surface, always acting as the **signed-in user** (subject to capability + rank rules): `useCreateWorkspace`, `useFetchWorkspace`, `useFetchManyWorkspaces`, `useUpdateWorkspace`, `useDeleteWorkspace`, `useTransferWorkspaceOwnership`, `useFetchWorkspaceMembers`, `useUpdateWorkspaceMember`, `useRemoveWorkspaceMember`, `useLeaveWorkspace`, `useCreateWorkspaceInvite`, `useFetchMyWorkspaceInvites`, `useAcceptWorkspaceInvite`/`useDeclineWorkspaceInvite`, `useFetchWorkspaceAuthority`, and more. The only extra reach on **`@sublay/node`** is acting **as a different user** via `actingUserId` (service key). There's **no `WorkspaceProvider`**: plain hooks, plus a list hook (**v7:** `useFetchManyWorkspacesWrapper`, **v8:** `useWorkspaceList`, keyed by a `listId`).
- **Webhooks**: invite lifecycle (`workspace.invite.*`), roster sync (`workspace.member.added` / `.removed`), and `workspace.deleted`.

### Chat *(chat bundle)*

Real-time **1:1 and group conversations**. Models: `Conversation`, `ConversationMember`, `ChatMessage`. Message reactions, threaded replies, read state, typing indicators, per-conversation mute, moderation. Real-time is WebSocket — the SDK connects automatically when `ChatProvider` is mounted (message delivery/read/typing handled for you). Can be space-scoped. The inbox is live too — new conversations, last-message previews, list ordering, and unread counts all update in real time across the whole conversation list, not just the open thread.

### Events *(events bundle)*

Full events surface: create/edit events (inline cover/gallery upload), paginated lists, the **RSVP lifecycle**, and **host/invite** management. Hooks authenticate as the logged-in user (no actor `userId`; the only `userId` args are *targets* on host/invite hooks). Models: `Event`, `EventInvite`, `EventRsvp`. Load one with `EventProvider`/`useEvent`; paginate lists with `useFetchManyEventsWrapper`. Space-scoping needs `spaces`, images need `files-images`, notifications need `notifications`.

### Follows *(follows bundle)*

**Unidirectional** relationship — A follows B, no approval needed. Follower/following counts, status checks, bulk queries. Distinct from Connections (below), which is bidirectional.

### Connections *(connections bundle)*

**Bidirectional, friend-style** relationship — one side sends a request, the other accepts. A separate bundle and model from Follows; don't assume having one implies the other.

## Cross-user systems

Systems that operate across users and content rather than being something a single user "owns."

### App Notifications *(notifications bundle)*

In-app notification records for users, also delivered to your server **via webhook** so you can bridge them downstream (push, email, etc.).

### Push Notifications *(push bundle)*

Native OS push to iOS (APNs), Android (FCM), and Web Push. Clients register devices with `usePushRegistration`; your backend sends with `push.send` (`@sublay/node`). Sublay can also **automatically** push in-app events (comments, mentions, follows, chat messages, …), with per-user type preferences, per-conversation mute, and dashboard-authored copy templates.

### Reputation *(reputation bundle)*

**Space-scoped**, not a single number. Each user accrues reputation into a **general (project-wide) bucket plus one bucket per space**; their `reputation` field is the maintained sum of all of them and is always returned. Missing buckets read as `0`, and scores can go negative. Reputation is **earned** automatically (creating entities/comments, receiving votes and reactions) or **granted** deliberately.

- Read per-space reputation by opting into a **`spaceReputation`** field on any user-returning response — request a specific space, the general bucket, or (on space-context endpoints) the space in context, optionally summing a space's whole subtree.
- **Reputation grants** — the primitive for tipping, bounties, awards, "best answer": a **transfer** (`sourceType: "user"`) debits the sender's bucket and credits the recipient's bucket for the same space (`useCreateReputationGrant`), while a **mint** (`sourceType: "app"`, service key only) creates or destroys reputation. A grant can annotate an entity, comment, or chat message (`include: "grants"` returns a per-item summary); the history is listable (`useFetchManyReputationGrantsWrapper`). Your app owns the rules for *why* a grant happens.
- Works with or without `spaces` (without, only the general bucket accrues).

### Moderation *(moderation bundle)*

Report flows for entities, comments, and chat messages (one `POST /reports` endpoint, `useCreateReport`); report **resolution** tooling; **user suspensions** (set from the dashboard or the report-handling flow); space-level moderation actions and ban management. Models include `Report`, `Suspension`, `Block`. Content carries a `moderationStatus` (`approved`/`removed`). **Suspension is enforced for you** (with the `moderation` bundle installed): a suspended user can still sign in but is blocked from all participation-writes — creating/editing content, comments, reactions, chat, uploads, etc., which return `403 user/suspended` — while a few self-limiting actions (change password, leave a space, unfollow) stay open. Enforcement is automatic and not per-action configurable.

**User blocking** also ships here: any user can block another (`useBlockManager`, `useBlockUser`). A block is silent and mutual — it removes follows/connections, freezes 1:1 DMs, stops comments/reactions/mentions/notifications between the two, and hides each from the other's feeds, search, and suggestions (shared group conversations are untouched).

## Platform capabilities

Not per-feature models — infrastructure you build *with*, layered over the models above.

### Custom Tables *(the "remaining 20%" of the data model)*

When app-specific data fits no built-in model, provision **your own tables** and CRUD their rows from the SDKs or dashboard.

- **Logical names, and only your tables**: you name a table `Events` and address it as `Events` — no prefixes to type. The custom-table API can **only** reach tables you created; built-in tables (`Comments`, `Users`, …) are never reachable through it.
- **Two flags you choose at create time** (per table, immutable after): `timestamps` (default **on**) and `paranoid` (default **off**, requires `timestamps`). `paranoid` turns deletes into **soft deletes** — a delete sets `deletedAt`, `restore` clears it, and `includeDeleted` surfaces them; without it, deletes are permanent.
- **Managed columns you never write to**: `id` (uuid PK, always), plus `createdAt`/`updatedAt` (when `timestamps` on) and `deletedAt` (when `paranoid` on). Trying to define a column with one of these names is rejected.
- **9 column types**: `text, integer, float, decimal, boolean, date, timestamp, uuid, json` — each with `nullable` + optional `defaultValue`.
- **Row access everywhere**: `client.table(name)` (node & js SDKs), `useTable(name)` (React/RN). **Management/DDL (create/drop table, add/drop column) is Node-SDK-service-key or dashboard only** — the JS SDK and React hook are row-only (they auth as an end user, hold no service key).
- **Limits**: 100 tables/project, 100 columns/table, 100 rows/bulk call.
- **Row access is per table.** Three settings, `readAccess` / `insertAccess` / `modifyAccess`, say who may use rows: the service key only, signed-in users, anyone, or (with **owned rows**, a managed `userId` author column) each user for their own rows. Tables created in the dashboard or through v8 start **locked to the service key**, so the JS SDK and React hooks get `401`/`403` until you open the settings they need. **v7:** tables created through the v7 API (or `createTable` in `@sublay/node` 7), and tables from before these settings existed, are **open to anyone**: lock them in the dashboard before storing anything private. **v8:** set access in `createTable` or `updateTableAccess`.

### Storage / Files & Images *(files-images bundle)*

Upload files/images on behalf of authenticated users; stored in managed cloud storage, served through Sublay URLs (credentials never hit the client). **v8:** those URLs are signed and expire in 24–48 hours, so store the file's `id`, never the URL. Two hooks:

- **`useUploadImage`** — server-side processing: variant generation (resize, format convert, EXIF strip). **v7:** each call passes a **processing mode** (`exact-dimensions`, `aspect-ratio-width/height-based`, `original-aspect`, `multi-aspect-ratio`). **v8:** the project's upload settings (dashboard) decide; a call takes no processing options.
- **`useUploadFile`** — generic upload, stored as-is.
- 50 MB per file. **v7:** an upload can name an entity/comment/space for **cascade deletion**. **v8:** these two hooks upload files attached to nothing; a record's own files go in that record's create or update call. Also backs avatars & banners.

### Semantic Search & AI *(ai-search bundle + PAID plan + authed user)*

Auto-embeds content on create/update (entities, comments, chat messages, users' profile text, spaces) — no config. Powers:

- **Semantic search** across three domains: content (entities/comments/messages, filterable by `sourceTypes`/space — optionally including child spaces — /conversation), users, spaces. Each result carries a `similarity` (0–1) + hydrated record. Hooks: `useSearchContent`, `useSearchUsers`, `useSearchSpaces`.
- **AI Ask** (`useAskContent`) — retrieval-augmented: streams a synthesized answer grounded in the project's content, along with the source records it drew from. Says so when the content doesn't cover the question.
- **Requires a paid plan AND an authenticated user** (the SDK handles the token/refresh). From a backend: **v7:** a service key can't call search, Ask, or matching at all (`401 auth/user-required`), so call them with the user's token; **v8:** a key names the user in `actingUserId`. Every call counts against that user's AI limits. On a free plan these return `403 project/plan-required`. Embedding runs in the background, so new content becomes searchable shortly after it's written.

### Interest Matching *(interest-matching bundle + ai-search + PAID plan)*

Matches people by **activity-derived interests**, not a static profile field. Activity across all three content types — **entities, comments, and chat messages** (private DMs excluded) — folds into a few decaying **interest facets** per user; `POST /match/users` ranks others against an asker — passively ("who's like me?") or by explicit topic. Facets decay (long half-life) so matches reflect *current* engagement.

- **Ordered prerequisites**: paid plan → install `ai-search` first → install `interest-matching` → turn on the `interestMatching.enabled` project setting. Calls require an authenticated user.
- Matches are **eventually consistent** — activity takes a little while to reflect, and a brand-new or low-activity user is hard to surface until they've been active. Sample content (the text explaining why two people overlap) is opt-in and off by default. Hooks/SDK: `useMatchUsers`, or `search.matchUsers` in `@sublay/js` (in `@sublay/node` on v8 only).

## Cross-cutting concepts

- **`foreignId`** — attach Sublay to *existing* content/users without migrating IDs. Address entities/users by your own ID or a static handle.
- **`include` params** — most fetches take an `include` array to hydrate related data (author, space, top comment, saved-state, files) in one round trip instead of N+1.
- **Lists & pagination** — browse/sort/filter hooks over entities (`useEntityList`) and spaces (`useSpaceList`), each keyed by a `listId`; **v8** adds `useWorkspaceList`. Most other lists (events, grants, …) use `useFetchMany…Wrapper` hooks.
- **Drafts, soft deletes** — entities support drafts. Deletes are hard by default; soft delete (`deletedAt`, excluded from reads) is opt-in — a paid-plan project setting for entities, or the `paranoid` flag on a custom table.
- **Service keys** — server-side (`@sublay/node`) power: act as a user or as your app, do DDL on custom tables, increment views. How a key names the user differs by version (see Users & auth). Never ship a service key to a client.
- **Plan vs bundle are orthogonal** — a feature can need its bundle (provisioning) *and* a paid plan. Paid-only today: semantic search, AI Ask, interest matching, and the entity/space deletion settings. A missing bundle is a 403 `database/tables-not-available`; a plan-gated AI call is a 403 `project/plan-required`.
- **Webhooks** — broadcast events after writes (`*.created.complete` / `*.updated.complete`, `notification.created`, `workspace.*`) and **blocking validation** webhooks your server can veto before users, entities, comments, spaces, or chat messages are created/updated.
- **Whitelist domains** in the dashboard for production web apps, or requests are rejected.

## Reaching past this map

This is the menu, not the spec. For anything concrete, go to the Sublay docs for the project's version (see [Docs lookup](#docs-lookup)). Both versions use the same folders:

- exact hook signatures, params, return shapes → the `sdk/*` and `hooks/*` pages
- endpoint paths, request/response bodies → the `api-reference/*` pages
- full field references → the `data-models/*` pages (including supporting models not detailed above — `Block`, `Rule`, `File`, `ConversationMember`, `ReputationGrant`, reputation buckets, and the rest)

Other live surfaces worth knowing: the dashboard is **`https://dash.sublay.io`** (bundles, custom-table editor, project settings, keys) and the API base is **`https://api.sublay.io`**. Prefer docs-sourced detail over memory for any specific claim about params, routes, or field names.
