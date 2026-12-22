# CalibGraph — Privacy Policy

**Effective date:** 22 December 2026  
**App name:** CalibGraph  
**Platform:** Atlassian Forge (Jira Cloud & Confluence Cloud)  
**App ID:** `ari:cloud:ecosystem::app/a5f6f528-7739-42cf-acbb-509dfb74f7e0`  
**Contact:** `sandeepkumar998855@gmail.com` or [GitHub Issues](https://github.com/xandie985/calibgraph-legal/issues)

---

## 1. Overview

CalibGraph helps engineering and quality teams trace Confluence specification revisions and parameter changes to dependent Confluence pages and Jira work items. CalibGraph runs **entirely inside Atlassian's Forge cloud platform** (`nodejs22.x` runtime) with **no external servers, no third-party analytics, and no external data egress**.

## 2. Data CalibGraph Accesses

Using standard Atlassian Forge permission scopes approved at installation, CalibGraph reads and interacts with:

- **Confluence spaces and pages** (`read:space:confluence`, `read:page:confluence`, `read:confluence-content.summary`, `write:page:confluence`, `delete:page:confluence`) — to detect tracked spec updates, follow links between pages, display status bylines, generate Change Impact Record pages when requested, and create or delete sample demo pages when explicitly triggered.
- **Jira work items and users** (`read:jira-work`, `write:jira-work`, `read:jira-user`) — to follow links to Jira issues, evaluate release gate conditions, create consolidated owner re-check tasks when requested, and resolve display names for recorded decisions.
- **Atlassian Teamwork Graph** (`read:graph:issue:jira`, `read:graph:issue-status:jira`, `read:graph:page:confluence`, `read:graph:space:confluence`, `read:graph:user:atlassian`) — read-only queries to discover existing relationships and owners between pages and work items.

## 3. Data CalibGraph Stores

All app state is stored solely within your Atlassian site's **Forge Key-Value Storage (`@forge/kvs`, scope `storage:app`)**, managed and hosted by Atlassian:

- **Personal data:** Atlassian `accountId` and `displayName` values associated with verification decisions (`Not affected`, `Acknowledged`, `On Hold`, `Release Hold`), spec revision publishes, and owner attribution in cached summaries.
- **Workspace configuration & metadata:** Tracked spec identifiers (Spec ID, Confluence page ID, space ID, revision labels, baseline spec text used for deterministic diffs), ripple summary/byline cache, revision-bound release gate records, SHA-256 hash-chained decision log entries, and app settings (such as optional strict separation of duties).

CalibGraph does **not** transmit customer data outside Atlassian's infrastructure, does **not** sell or share data with third parties, and does **not** train any machine-learning models on your content.

**Optional AI features (Forge LLM):** When a user clicks **AI second opinion**, CalibGraph sends the page text (up to 12,000 characters) and a summary of the spec change to a Claude model hosted by Atlassian. When a user clicks **Draft a change**, it sends the quoted sentence and the spec change. Any names or emails typed in that text are included. CalibGraph does not add account IDs or decision history to what it sends. Suggestions, quotes and drafts are saved in Atlassian-hosted app storage. Each draft is stored with the account ID of the user who requested it and can't be used after 30 minutes. AI never decides a status. If a user approves a draft, the page is updated and CalibGraph's normal rules check it again. Jira administrators can turn these features off.

## 4. Access Control & Security

- Read checks respect the calling user's Jira and Confluence permissions so restricted page titles are not exposed to unauthorized viewers.
- Only the spec page owner or a Jira administrator can track, publish, or stop tracking a spec.
- Only a Jira administrator can modify app-level settings (such as strict separation of duties).
- Data at rest and in transit is protected by Atlassian Forge's managed infrastructure.

## 5. Rovo Integration

CalibGraph provides a Rovo agent (`CalibGraph Analyst`) and skill with six actions:

- **Five actions don't change Jira or Confluence content:** `get-spec-ripple`, `check-release-gate`, `get-spec-diff`, `verify-audit-chain` and `preview-owner-tasks`.
- **One action creates Jira tasks:** `create-owner-tasks` creates the re-check tasks shown in a preview. The agent is instructed to call it only after the user confirms.

Each task can include the owner's name, links to the affected items and their status, and is assigned to the owner where possible. Each preview is saved in Atlassian-hosted app storage with the account ID of the user who requested it. Only that user can use it, only once, and not after it expires.

The actions run inside Atlassian's platform and check the calling user's access permissions. Messages typed to the agent are processed by Atlassian Rovo.

## 6. Data Retention & Deletion

- Stored data remains in your Atlassian site's Forge storage while the app is installed.
- Demo records created by the **Load Demo Data** action can be removed at any time using the **Remove Demo Data** control inside the app.
- Uninstalling CalibGraph stops all app processing; Atlassian manages removal of Forge app storage in accordance with the [Atlassian Cloud Privacy Policy](https://www.atlassian.com/legal/privacy-policy).
- To request deletion or ask questions about stored personal data, contact **`sandeepkumar998855@gmail.com`** or open an issue at <https://github.com/xandie985/calibgraph-legal/issues>.

## 7. Changes to This Policy

Updates to this policy will be posted in this repository with an updated effective date.
