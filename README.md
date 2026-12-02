# JSM Customer Portal (`jsm-portal-prod`)

A production customer portal for **Jira Service Management (JSM)** built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Auth.js (NextAuth v5)**.

Features include identity-only Atlassian OAuth 2.0 (3LO) Single Sign-On (with optional Microsoft 365 / Entra ID SSO), `@emsmc.com` domain enforcement, multi-space JSM request catalog browsing, dynamic Jira/ProForma form rendering, Confluence Knowledge Base search and native article viewing (with optional folder locking and image proxying), and a customer ticket dashboard with workflow progression timelines, comments, and cancellation support.

---

## Table of Contents

1. [Architecture & Authentication Flow](#architecture--authentication-flow)
2. [API Reference](#api-reference)
   - [Internal Next.js Route Handlers](#1-internal-nextjs-route-handlers)
   - [External Atlassian JSM REST APIs](#2-external-atlassian-jsm-rest-apis)
   - [External Jira Platform REST APIs (v3)](#3-external-jira-platform-rest-apis-v3)
   - [External Atlassian Forms (ProForma) Cloud APIs](#4-external-atlassian-forms-proforma-cloud-apis)
   - [External Confluence Cloud REST APIs](#5-external-confluence-cloud-rest-apis)
   - [External Authentication Endpoints](#6-external-authentication-endpoints)
3. [Supported JSM & ProForma Field Types](#supported-jsm--proforma-field-types)
4. [Knowledge Base Integration & Folder Locking](#knowledge-base-integration--folder-locking)
5. [Environment Configuration](#environment-configuration)
6. [Local Development & Build](#local-development--build)

---

## Architecture & Authentication Flow

Access control is enforced at the network boundary using Next.js 16 [`proxy.ts`](proxy.ts). Unauthenticated page requests redirect to `/login`, while unauthenticated `/api/*` requests return HTTP `401`. Only verified `@emsmc.com` accounts are permitted to sign in, and sandbox Atlassian sites are strictly rejected in favor of production (`emsmc1.atlassian.net`).

```mermaid
flowchart TD
    A[Incoming Request] --> B{proxy.ts: Active Session?}
    B -- No, Page --> C[Redirect to /login]
    B -- No, /api/* --> C2[Return 401 Unauthorized]
    C --> D[Atlassian OAuth 3LO or Optional Microsoft Entra ID]
    D --> E{Verified @emsmc.com Email?}
    E -- No --> E2[AccessDenied]
    E -- Yes --> F[JWT Session Established]

    B -- Yes --> G[Portal UI & /api/jsm/* Handlers]
    F --> G
    G --> H["Service Account Basic Auth (Primary)<br/>JIRA_USER_EMAIL + JIRA_API_TOKEN"]
    G -. "Fallback if Basic Auth unset &<br/>product OAuth scopes enabled" .-> I["User OAuth Bearer Token<br/>+ Cloud ID"]
    H --> J[Jira Cloud / JSM / ProForma / Confluence APIs]
    I --> J
```

### Dual-Identity Execution Model

1. **User Identity (Auth.js Session)**:
   - Uses Atlassian OAuth 2.0 (3LO) with identity-only scopes (`read:me offline_access`) by default, plus optional Microsoft 365 / Entra ID SSO.
   - Because product scopes are not required by default, employees without a paid Jira, JSM Agent, or Confluence seat can sign in without hitting Atlassian's license access screen.
2. **Backend Service Account (`JIRA_USER_EMAIL` + `JIRA_API_TOKEN`)**:
   - Executes server-side Jira, JSM, ProForma, and Confluence API requests on behalf of the signed-in user (including `raiseOnBehalfOf` ticket creation, reporter-scoped JQL ticket queries, and Confluence HTML/image proxying).
   - If Service Account credentials are omitted and full product OAuth scopes are configured via `ATLASSIAN_OAUTH_SCOPES`, `lib/jira.ts` falls back to the user's OAuth Bearer token.

---

## API Reference

### 1. Internal Next.js Route Handlers

Active internal endpoints consumed by the portal frontend.

| Endpoint | Method | Description | Query / Body Parameters |
| :--- | :--- | :--- | :--- |
| [`/api/jsm/spaces`](app/api/jsm/spaces/route.ts) | `GET` | Lists JSM service desks enriched with Jira project categories and resolved customer portal IDs. | None |
| [`/api/jsm/request-types`](app/api/jsm/request-types/route.ts) | `GET` | Fetches portal-visible request types and native groups for a single service desk or across all/category-filtered desks. | `serviceDeskId` (ID or `all`), `spaceCategory` (optional), `includeHidden` (optional boolean) |
| [`/api/jsm/fields/[id]`](app/api/jsm/fields/%5Bid%5D/route.ts) | `GET` | Fetches standard JSM fields and merges attached ProForma form questions in visual layout order. | Route `id`: Request Type ID<br>Query `serviceDeskId` (optional, defaults to configured desk) |
| [`/api/jsm/directory`](app/api/jsm/directory/route.ts) | `GET` | Typeahead search for User Picker and Group Picker fields. | `type`: `user` \| `group`<br>`query`: search string |
| [`/api/jsm/submit`](app/api/jsm/submit/route.ts) | `POST` | Creates a JSM ticket (with `raiseOnBehalfOf` and customer auto-provisioning fallback) and attaches/saves ProForma answers. | `{ serviceDeskId, requestTypeId, requestTypeName, formId, fieldValues, fields, userEmail }` |
| [`/api/jsm/knowledgebase`](app/api/jsm/knowledgebase/route.ts) | `GET` | Searches Knowledge Base articles (via JSM KB API or folder-locked Confluence CQL) and filters restricted spaces. | `query`: search string<br>`serviceDeskId` (optional) |
| [`/api/jsm/knowledgebase/articleUrl`](app/api/jsm/knowledgebase/articleUrl/route.ts) | `GET` | Fetches full Confluence article HTML and metadata, enforces folder locks, rewrites media URLs to the image proxy, and reads `rt-*` labels. | `articleId`: Confluence page ID<br>`serviceDeskId` (optional) |
| [`/api/jsm/knowledgebase/image`](app/api/jsm/knowledgebase/image/route.ts) | `GET` | Server-side proxy streaming Confluence images and full-resolution lightbox attachments from authorized Atlassian domains. | `url`: Atlassian image URL<br>`full`: `1` \| `true` (optional) |
| [`/api/jsm/tickets`](app/api/jsm/tickets/route.ts) | `GET` | Retrieves the signed-in user's tickets via Jira Cloud JQL search. | Optional: `search` (or `q`), `space` (or `project`), `column`, `value`, `limit` (default `100`) |
| [`/api/jsm/tickets/[id]`](app/api/jsm/tickets/%5Bid%5D/route.ts) | `GET` | Retrieves ticket details, Jira metadata (priority, assignee, project), status history timeline, and public comments. | Route `id`: Issue Key (e.g. `ITSD-101`) |
| [`/api/jsm/tickets/[id]/comment`](app/api/jsm/tickets/%5Bid%5D/comment/route.ts) | `POST` | Adds a public customer comment to an existing ticket. | `{ body: string }` |
| [`/api/jsm/tickets/[id]/cancel`](app/api/jsm/tickets/%5Bid%5D/cancel/route.ts) | `POST` | Cancels or withdraws a ticket via JSM customer transition, Jira Core workflow transition, or a fallback cancellation comment + label. | Route `id`: Issue Key |
| [`/api/auth/[...nextauth]`](app/api/auth/%5B...nextauth%5D/route.ts) | `GET`, `POST` | Auth.js (NextAuth v5) handler for Atlassian OAuth 2.0 (3LO) and optional Microsoft Entra ID SSO. | Handled by Auth.js |

---

### 2. External Atlassian JSM REST APIs

Direct Jira Service Management REST endpoints called by the backend route handlers.

| Endpoint | Method | Purpose in Portal |
| :--- | :--- | :--- |
| `/rest/servicedeskapi/servicedesk` | `GET` | Lists all available service desks across the instance. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}` | `GET` | Fetches service desk metadata and underlying `projectId`. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/requesttype` | `GET` | Fetches request types for a service desk. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/requesttypegroup` | `GET` | Retrieves native portal request type group categories. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/requesttype/{requestTypeId}/field` | `GET` | Fetches standard visible request type fields and validation schemas. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/user?query={query}` | `GET` | Customer directory fallback search for User Picker fields. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/knowledgebase/article` | `GET` | Searches JSM-linked Knowledge Base articles (falls back to `/rest/servicedeskapi/knowledgebase/article` on `404`). |
| `/rest/servicedeskapi/request` | `POST` | Creates a customer ticket with `requestFieldValues` and optional `raiseOnBehalfOf`. |
| `/rest/servicedeskapi/customer` | `POST` | Auto-provisions a JSM customer account when `raiseOnBehalfOf` fails for a first-time user. |
| `/rest/servicedeskapi/servicedesk/{serviceDeskId}/customer` | `POST` | Adds an auto-provisioned customer `accountId` to the target service desk. |
| `/rest/servicedeskapi/request/{issueIdOrKey}` | `GET` | Fetches ticket status, creation date, reporter info, and customer portal web link. |
| `/rest/servicedeskapi/request/{issueIdOrKey}/status` | `GET` | Fetches customer-facing status transition history for the workflow timeline. |
| `/rest/servicedeskapi/request/{issueIdOrKey}/comment?public=true` | `GET` | Retrieves public customer comments for a ticket. |
| `/rest/servicedeskapi/request/{issueIdOrKey}/comment` | `POST` | Posts a public comment or fallback cancellation request (`{ body, public: true }`). |
| `/rest/servicedeskapi/request/{issueIdOrKey}/transition` | `GET`, `POST` | Discovers and executes customer-facing cancel/withdraw transitions. |

---

### 3. External Jira Platform REST APIs (v3)

Project metadata, directory lookups, JQL searches, and workflow fallbacks.

| Endpoint | Method | Purpose in Portal |
| :--- | :--- | :--- |
| `/rest/api/3/project` | `GET` | Maps Jira projects to their `projectCategory` names across service desks. |
| `/rest/api/3/project/{projectId}` | `GET` | Verifies project category for a single service desk lookup. |
| `/rest/api/3/user/picker?query={query}&maxResults=25&showAvatar=true` | `GET` | Primary typeahead search for User Picker fields (display names, avatars, `accountId`). |
| `/rest/api/3/user/search?query={query}` | `GET` | Fallback User Picker lookup and reporter `accountId` resolution for ticket queries. |
| `/rest/api/3/group/picker?query={query}&maxResults=25` | `GET` | Typeahead lookup for Jira Group Picker fields. |
| `/rest/api/3/search/jql?jql={jql}` | `GET` | Primary Jira Cloud v3 JQL query endpoint for customer tickets (falls back to `/rest/api/3/search`). |
| `/rest/api/3/issue/{issueIdOrKey}` | `GET` | Fetches issue metadata (summary, priority, assignee, project, status) for ticket details and cancellation pre-checks. |
| `/rest/api/3/issue/{issueIdOrKey}` | `PUT` | Adds the `cancellation-requested` label when direct workflow cancellation is unavailable. |
| `/rest/api/3/issue/{issueIdOrKey}/transitions` | `GET`, `POST` | Fallback Jira Core workflow transition discovery and execution for ticket cancellation. |
| `/rest/api/3/issue/{issueIdOrKey}/comment` | `POST` | Posts ADF-formatted cancellation notes/requests when Jira Core transition or fallback runs. |
| `/_edge/tenant_info` | `GET` | Resolves Jira Cloud ID (`cloudId`) dynamically when `ATLASSIAN_CLOUD_ID` is not set. |

---

### 4. External Atlassian Forms (ProForma) Cloud APIs

Form schema discovery and answer submission (`https://api.atlassian.com/jira/forms/cloud/{cloudId}`).

| Endpoint | Method | Purpose in Portal |
| :--- | :--- | :--- |
| `/project/{projectId}/form` | `GET` | Lists ProForma forms in the project and matches the form attached to a request type. |
| `/project/{projectId}/form/{formId}` | `GET` | Fetches the full form design schema (questions, visual layout order, choices, validation). |
| `/issue/{issueId}/form` | `POST` | Attaches a ProForma form template to a newly created ticket (`{ formTemplate: { id: formId } }`). |
| `/issue/{issueId}/form/{attachedFormId}` | `PUT` | Submits structured question answers (`{ answers: { [qId]: { text, choices, users, groups, date, time, number } } }`). |

---

### 5. External Confluence Cloud REST APIs

Native Knowledge Base article rendering, media proxying, and optional folder-locked search.

| Endpoint | Method | Purpose in Portal |
| :--- | :--- | :--- |
| `/wiki/rest/api/content/{articleId}` | `GET` | Fetches article HTML (`body.view`), `rt-*` labels, version/author metadata, space info, and ancestors. |
| `/wiki/rest/api/search?cql={cql}` | `GET` | Runs CQL searches scoped to allowed Confluence folders when folder lock is active, and verifies folder ancestry. |
| `/wiki/api/v2/pages/{articleId}/ancestors` | `GET` | Fallback ancestor verification for Confluence folder nodes when folder lock is active. |
| `/wiki/download/...` (proxied media URLs) | `GET` | Streams authenticated Confluence inline images and full-resolution lightbox attachments via `/api/jsm/knowledgebase/image`. |

---

### 6. External Authentication Endpoints

| Endpoint | Method | Purpose in Portal |
| :--- | :--- | :--- |
| `https://auth.atlassian.com/oauth/token` | `POST` | Refreshes expired Atlassian OAuth access tokens using rotating refresh tokens (`auth.ts`). |
| `https://api.atlassian.com/oauth/token/accessible-resources` | `GET` | Resolves production site `cloudId` when product OAuth scopes are configured (`auth.ts`, `lib/jira.ts`). |
| `https://login.microsoftonline.com/{tenant}/v2.0` | OIDC | Optional Microsoft 365 / Entra ID SSO provider when enabled (`auth.ts`). |

---

## Supported JSM & ProForma Field Types

Field mapping and payload serialization handled by [`app/api/jsm/fields/[id]/route.ts`](app/api/jsm/fields/%5Bid%5D/route.ts), [`components/DynamicForm.tsx`](components/DynamicForm.tsx), and [`app/api/jsm/submit/route.ts`](app/api/jsm/submit/route.ts):

| Field Format | JSM Schema / ProForma Code | Jira `requestFieldValues` Payload | ProForma `answers` Payload |
| :--- | :--- | :--- | :--- |
| **Single User Picker** | `user` / `us` | `{ accountId: "..." }` | `{ users: ["..."] }` |
| **Multi User Picker** | `array<user>` / `um` | `[{ accountId: "..." }]` | `{ users: ["..."] }` |
| **Single Group Picker** | `group` / `gr` | `{ name: "..." }` | `{ groups: ["..."] }` |
| **Multi Group Picker** | `array<group>` / `gm` | `[{ name: "..." }]` | `{ groups: ["..."] }` |
| **Cascading Select** | `cascadingselect` / `cs` | `{ id: "parent_id", child: { id: "child_id" } }` | `{ choices: ["parent_id", "child_id"] }` |
| **Dropdown / Priority / Components** | `option`, `priority`, `components` / `cd` | `{ id: "opt_101" }` | `{ choices: ["opt_101"] }` |
| **Radio Buttons** | `radiobuttons` / `cr` | `{ id: "opt_101" }` | `{ choices: ["opt_101"] }` |
| **Checkboxes / Multi-Select** | `array<option>` / `cm` | `[{ id: "opt_1" }, { id: "opt_2" }]` | `{ choices: ["opt_1", "opt_2"] }` |
| **Labels / Tags** | `array<string>` / `labels` | `["security", "cloud"]` | `{ choices: ["security", "cloud"] }` |
| **Date Picker** | `date` / `da`, `df` | `"2026-09-01"` | `{ date: "2026-09-01" }` |
| **DateTime Picker** | `datetime` / `dt` | `"2026-09-01T14:30"` | `{ text: "2026-09-01T14:30" }` |
| **Time Picker** | `time` / `ti` | `"14:30"` | `{ time: "14:30" }` |
| **Number** | `number` / `nu` | `42` | `{ number: 42, text: "42" }` |
| **Email** | `email` / `em` | `"user@emsmc.com"` | `{ text: "user@emsmc.com" }` |
| **URL** | `url` / `url` | `"https://..."` | `{ text: "https://..." }` |
| **Asset / Insight** | `asset` / `cmdb` | `[{ key: "AST-10021" }]` | `{ text: "AST-10021" }` |
| **Paragraph / Textarea** | `textarea` / `pa`, `tl` | `"Multi-line text..."` | `{ text: "..." }` |
| **Text (Single Line)** | `string` / `te`, `ts` | `"Summary text"` | `{ text: "..." }` |
| **File Attachment (UI)** | `attachment` / `at` | Client file selector UI only (binary upload is not sent by `/api/jsm/submit`) | Skipped |
| **Info / Banner** | `info` / `in`, `message` | Client-side callout box | N/A |

---

## Knowledge Base Integration & Folder Locking

- **Native Article Rendering**: Articles at `/article/[id]` are fetched server-side via the Service Account (`JIRA_USER_EMAIL` + `JIRA_API_TOKEN`) so portal users do not need individual Confluence licenses. Inline Atlassian images and attachment links are automatically rewritten to `/api/jsm/knowledgebase/image`.
- **Restricted Space Filtering**: Search results automatically exclude internal/compliance spaces (e.g., `compliance`, `legal`, `audit`, `grc`, `soc2`, `confidential`, `governance`) and articles prefixed with `[compliance]`, `[internal]`, or `[confidential]`.
- **Optional Confluence Folder Lock**: You can restrict Knowledge Base search and article viewing to specific Confluence folders or parent pages via [`lib/confluence-folders.ts`](lib/confluence-folders.ts) (`ALLOWED_CONFLUENCE_FOLDERS`) and/or the `CONFLUENCE_FOLDER_IDS` environment variable.
- **Request Type Linking**: Confluence pages labeled `rt-{requestTypeId}` automatically link the article's ticket-creation CTA to that JSM request type.

### Atlassian Developer Console OAuth Scopes

With the default Service Account backend architecture, the Atlassian OAuth 2.0 (3LO) app only needs:
- `read:me`
- `offline_access`

*(Additional Jira/JSM/Confluence OAuth scopes are only needed if you intentionally omit `JIRA_USER_EMAIL`/`JIRA_API_TOKEN` and override `ATLASSIAN_OAUTH_SCOPES` to use user-delegated OAuth tokens.)*

---

## Environment Configuration

Copy [`.env.example`](.env.example) to `.env.local` and configure the variables used by the application:

```env
# Atlassian Production Cloud Instance (sandbox URLs are rejected)
JIRA_BASE_URL=https://emsmc1.atlassian.net
JIRA_SERVICE_DESK_ID=1

# Backend Service Account (Jira, JSM, ProForma & Confluence Basic Auth)
JIRA_USER_EMAIL=service-account@emsmc.com
JIRA_API_TOKEN=<atlassian-api-token>

# Optional: Atlassian Cloud ID (auto-resolved via /_edge/tenant_info if omitted)
ATLASSIAN_CLOUD_ID=

# Optional: Restrict KB search & viewing to specific Confluence Folder/Page IDs or URLs (comma-separated)
CONFLUENCE_FOLDER_IDS=

# Auth.js / NextAuth Configuration
AUTH_SECRET=<generated-secret>
AUTH_URL=http://localhost:3001
AUTH_TRUST_HOST=true

# Atlassian OAuth 2.0 (3LO)
# Accepts AUTH_ATLASSIAN_ID / AUTH_ATLASSIAN_SECRET or ATLASSIAN_CLIENT_ID / ATLASSIAN_CLIENT_SECRET
ATLASSIAN_CLIENT_ID=<atlassian-client-id>
ATLASSIAN_CLIENT_SECRET=<atlassian-client-secret>
ATLASSIAN_OAUTH_SCOPES=read:me offline_access

# Optional: Microsoft 365 / Entra ID SSO (set NEXT_PUBLIC_ENABLE_MICROSOFT_SSO=true to show on /login)
NEXT_PUBLIC_ENABLE_MICROSOFT_SSO=false
AUTH_MICROSOFT_ENTRA_ID_ID=
AUTH_MICROSOFT_ENTRA_ID_SECRET=
AUTH_MICROSOFT_ENTRA_ID_ISSUER=
```

---

## Local Development & Build

### Install Dependencies
```bash
npm install
```

### Run Development Server
```bash
npm run dev
```

The portal runs at [http://localhost:3001](http://localhost:3001).

### Lint, Production Build & Start
```bash
npm run lint
npm run build
npm start
```
