# Effective API endpoints

Every current Effective API endpoint, grouped by area. `discover` ranks endpoints for a task, and `inspect` returns current inputs and responses. When a line names a tool and op and the connector has that tool, call the endpoint through it. Otherwise use a path as `effective://api<path>`: `list` or `read` for anything that reads, including most POSTs that search or list (`inspect` shows the tool an endpoint needs), and `mutate` only for a change the user asked for. With an API key, follow https://docs.effectiveai.app/getting-started/agent-setup.md to call it directly.

## Contents

- [Access](#access)
- [Agents](#agents)
- [Answers](#answers)
- [Apps](#apps)
- [Artifacts](#artifacts)
- [Assets](#assets)
- [Azure Repos](#azure-repos)
- [Calendar](#calendar)
- [Carrier groups](#carrier-groups)
- [Carriers](#carriers)
- [Companies](#companies)
- [Connections](#connections)
- [Email addresses](#email-addresses)
- [Environments](#environments)
- [Events](#events)
- [Extraction packets](#extraction-packets)
- [Filing desk](#filing-desk)
- [Filing objections](#filing-objections)
- [Filings](#filings)
- [Florida Market Share](#florida-market-share)
- [Form comparisons](#form-comparisons)
- [GitHub Connections](#github-connections)
- [Groups](#groups)
- [Insurance Types](#insurance-types)
- [Jurisdictions](#jurisdictions)
- [LLM](#llm)
- [Loss reviews](#loss-reviews)
- [Managed Filing Checks](#managed-filing-checks)
- [Managed Filings](#managed-filings)
- [Managed Products](#managed-products)
- [Market raters](#market-raters)
- [MGAs](#mgas)
- [NAIC statutory data](#naic-statutory-data)
- [Objections](#objections)
- [OSHA](#osha)
- [People](#people)
- [Phone](#phone)
- [Phone calls](#phone-calls)
- [Policy Desk](#policy-desk)
- [Procedure runs](#procedure-runs)
- [Procedure tasks](#procedure-tasks)
- [Procedure triggers](#procedure-triggers)
- [Procedures](#procedures)
- [Product timelines](#product-timelines)
- [Product types](#product-types)
- [Products](#products)
- [Projects](#projects)
- [Public links](#public-links)
- [Rater rebuilds](#rater-rebuilds)
- [Records](#records)
- [Regulatory documents](#regulatory-documents)
- [SERFF Imports](#serff-imports)
- [SERFF Insurance Types](#serff-insurance-types)
- [Sessions](#sessions)
- [Sign-offs](#sign-offs)
- [Skills](#skills)
- [Slack](#slack)
- [Underwriting submissions](#underwriting-submissions)
- [Underwriting test cases](#underwriting-test-cases)
- [Users](#users)
- [Vault](#vault)
- [Views](#views)
- [Webhooks](#webhooks)
- [Your programs](#your-programs)
- [Your raters](#your-raters)

## Access

- `GET /access/{resource}` — Read a resource access list
- `PUT /access/{resource}` — Replace a resource access list
- `PATCH /access/{resource}` — Change selected resource access

## Agents

- `GET /agents/models` — List agent models
- `GET /agents` — List available agents
- `POST /agents` — Create an agent
- `GET /agents/{id}` — Get a saved agent
- `DELETE /agents/{id}` — Delete a saved agent
- `POST /agents/{id}/versions` — Save an agent version
- `GET /agents/{id}/versions` — List an agent’s versions

## Answers

- `POST /answers` — Schedule an answer to a question (agent, op: ask)
- `GET /answers/{id}` — Get answer status or completed result (agent, op: answer)

## Apps

- `POST /apps/apps` — Create an app (apps, op: author, action: create)
- `GET /apps/apps` — List apps (apps, op: list)
- `GET /apps/apps/{appId}` — Get an app (apps, op: get)
- `GET /apps/apps/{appId}/background-runner` — Get whom an app’s background procedure runs act as
- `PUT /apps/apps/{appId}/background-runner` — Turn on an app’s background procedure runs as you
- `DELETE /apps/apps/{appId}/background-runner` — Turn off an app’s background procedure runs
- `GET /apps/apps/{appId}/email-recipients` — Get an app’s email recipient grant
- `PUT /apps/apps/{appId}/email-recipients` — Replace an app’s email recipient grant
- `GET /apps/tools` — List an app’s tools (apps, op: get)
- `GET /apps/preview-skills` — Get the skills of an app preview
- `POST /apps/tool-calls` — Call an app tool (apps, op: call)
- `GET /apps/previews/{previewKey}` — Identify the source serving a hosted branch preview
- `POST /apps/deployments` — Deploy an app (apps, op: preview, action: deploy; or op: deployments, action: publish)
- `GET /apps/deployments` — List an app’s deployments (apps, op: deployments, action: list)
- `POST /apps/apps/{appId}/live` — Set the live deployment (apps, op: deployments, action: rollback)
- `GET /apps/deployments/{deploymentId}` — Get a deployment (apps, op: deployments, action: get)
- `POST /apps/release-uploads` — Upload a release bundle (apps, op: preview, action: prepare or complete)
- `POST /apps/release-bundles` — Upload a release bundle through the API
- `POST /apps/webhooks` — Create a signed app webhook
- `GET /apps/webhooks` — List app webhooks
- `GET /apps/webhooks/{webhookId}` — Get an app webhook
- `DELETE /apps/webhooks/{webhookId}` — Delete an app webhook
- `POST /apps/webhooks/{webhookId}/rotate-secret` — Rotate an app webhook signing secret
- `POST /apps/event-subscriptions` — Create an app event subscription
- `GET /apps/event-subscriptions` — List app event subscriptions
- `GET /apps/event-subscriptions/{subscriptionId}` — Get an app event subscription
- `DELETE /apps/event-subscriptions/{subscriptionId}` — Delete an app event subscription
- `POST /apps/event-subscriptions/{subscriptionId}/pause` — Pause an app event subscription
- `POST /apps/event-subscriptions/{subscriptionId}/resume` — Resume an app event subscription
- `GET /apps/event-deliveries` — List app event deliveries
- `GET /apps/secrets` — List app secrets
- `PUT /apps/secrets/{name}` — Set an app secret
- `DELETE /apps/secrets/{name}` — Delete an app secret
- `GET /apps/logs` — List app logs (apps, op: logs)
- `POST /apps/sign-ins` — Sign a browser in to an app (apps, op: preview, action: signIn)
- `GET /apps/comments` — List an app’s comments
- `POST /apps/comments` — Comment on an app
- `PATCH /apps/comment-threads/{threadId}` — Resolve or reopen a comment thread on an app
- `GET /apps/source` — Download an app’s source
- `GET /apps/apps/{appId}/starter` — Get the latest starter for an app
- `GET /apps/apps/{appId}/starter/scripts` — Get the latest starter scripts for an app
- `GET /apps/apps/{appId}/draft-data` — Get your saved draft data
- `POST /apps/apps/{appId}/draft-data` — Save your draft data
- `POST /apps/git-access` — Get temporary Git access to an app (apps, op: author, action: source)
- `POST /apps/source-commits` — Save an app’s source
- `POST /apps/merges` — Merge a branch into main (apps, op: deployments, action: merge)
- `POST /apps/live-previews` — Start or update an app’s live preview (apps, op: preview, action: startLive)
- `GET /apps/live-previews` — Get an app’s live preview (apps, op: preview, action: liveStatus)
- `DELETE /apps/live-previews` — Stop an app’s live preview (apps, op: preview, action: stopLive)

## Artifacts

- `GET /artifacts/search` — Search the text of a project’s files (artifacts, op: search)
- `GET /artifacts/{artifactId}` — Get artifact metadata and content links (artifacts, op: info)
- `PATCH /artifacts/{artifactId}` — Rename an artifact (artifacts, op: rename)
- `DELETE /artifacts/{artifactId}` — Delete an artifact (artifacts, op: delete)
- `GET /artifacts/{artifactId}/text` — Read a bounded chunk of extracted artifact text (artifacts, op: read; or filings, op: document_text)
- `GET /artifacts/{artifactId}/download` — Download one immutable artifact version (artifacts, op: download)
- `POST /artifacts/uploads` — Upload a document to the Vault (artifacts, op: upload)
- `POST /artifacts/uploads/complete` — Save an uploaded document (artifacts, op: complete)
- `POST /artifacts/imports` — Save a file attached in ChatGPT
- `POST /artifacts` — Create a text artifact in the Vault (artifacts, op: create)
- `PUT /artifacts/{artifactId}/content` — Replace an artifact’s text (artifacts, op: update)
- `PATCH /artifacts/{artifactId}/content` — Edit parts of an artifact’s text (artifacts, op: edit)
- `POST /artifacts/{artifactId}/move` — Move an artifact to another folder (artifacts, op: move)
- `POST /artifacts/{artifactId}/undelete` — Bring back a deleted artifact (artifacts, op: undelete)
- `GET /artifacts/{artifactId}/versions` — List an artifact’s versions (artifacts, op: versions)
- `POST /artifacts/{artifactId}/versions/{versionId}/restore` — Restore an earlier version of an artifact (artifacts, op: restore)
- `GET /artifacts/{artifactId}/comments` — List the comments on a file (artifacts, op: comments)
- `POST /artifacts/{artifactId}/comments` — Comment on a file (artifacts, op: comment)
- `PATCH /artifacts/{artifactId}/comment-threads/{threadId}` — Resolve, reopen or move a comment thread on a file (artifacts, op: resolve)

## Assets

- `POST /assets` — Publish an Asset (artifacts, op: publish)
- `GET /assets` — List Assets (artifacts, op: list)
- `GET /assets/{assetId}` — Get an Asset
- `PATCH /assets/{assetId}` — Update an Asset’s details
- `DELETE /assets/{assetId}` — Unpublish an Asset
- `PUT /assets/{assetId}/content` — Replace an Asset’s content

## Azure Repos

- `GET /azure-devops/repositories` — List your shared Azure repositories
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}` — Get an Azure DevOps repository
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/tree` — List files and directories in an Azure DevOps repository
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/file` — Read a file from an Azure DevOps repository
- `POST /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests` — Open a Pull Request on an Azure DevOps repository
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests` — List pull requests in an Azure DevOps repository
- `PATCH /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}` — Edit an Azure DevOps pull request
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}` — Inspect an Azure DevOps pull request and its merge status
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/threads` — Read Azure DevOps pull request review threads
- `POST /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/threads/{threadId}/comments` — Reply to an Azure DevOps pull request thread
- `PATCH /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/threads/{threadId}` — Resolve or reopen an Azure DevOps pull request thread
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/checks` — Check what blocks an Azure DevOps pull request from merging
- `GET /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/files` — List changed files and patches in an Azure DevOps pull request
- `POST /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/comments` — Add a conversation comment on an Azure DevOps pull request
- `POST /azure-devops/repositories/{selectionId}/{repositoryId}/pull-requests/{pullRequestId}/complete` — Merge an Azure DevOps pull request

## Calendar

- `GET /calendar/calendars` — List calendars for a connected account
- `GET /calendar/calendars/{calendarId}` — Get calendar metadata
- `GET /calendar/calendars/{calendarId}/busy` — List busy intervals on a calendar
- `GET /calendar/calendars/{calendarId}/events` — List events on a calendar
- `POST /calendar/calendars/{calendarId}/events` — Create a calendar event
- `GET /calendar/calendars/{calendarId}/events/{eventId}` — Get a calendar event
- `PATCH /calendar/calendars/{calendarId}/events/{eventId}` — Update a calendar event
- `POST /calendar/calendars/{calendarId}/events/{eventId}/respond` — Respond to a calendar invitation without email

## Carrier groups

- `GET /insurance/carrier-groups` — List carrier groups
- `GET /insurance/carrier-groups/{id}` — Get a carrier group

## Carriers

- `GET /insurance/carriers` — List carriers
- `GET /insurance/carriers/{id}` — Get a carrier

## Companies

- `GET /insurance/managed-filings/companies` — Find companies for filing preparation
- `POST /insurance/managed-filings/companies` — Create a company for filing preparation
- `GET /insurance/managed-filings/companies/{id}` — Get one company for filing preparation

## Connections

- `GET /connection-providers` — List connection providers
- `GET /connections` — List connections
- `POST /connections` — Create a connection
- `GET /connections/{connectionId}` — Get a connection
- `PATCH /connections/{connectionId}` — Update a connection
- `DELETE /connections/{connectionId}` — Delete a connection
- `POST /connections/{connectionId}/check` — Check a connection

## Email addresses

- `POST /email/inboxes` — Create a dedicated email inbox
- `GET /email/inboxes` — List email inboxes
- `GET /email/inboxes/{inboxId}` — Read an email inbox
- `DELETE /email/inboxes/{inboxId}` — Close an email inbox
- `GET /email/inboxes/{inboxId}/messages` — List mail in an inbox
- `GET /email/inboxes/{inboxId}/messages/{messageId}` — Read a message in an inbox
- `GET /email/inboxes/{inboxId}/messages/{messageId}/attachments/{attachmentId}` — Download an email attachment
- `GET /email/addresses` — List email addresses
- `POST /email/addresses` — Create an email address
- `GET /email/addresses/{addressId}` — Get an email address
- `PATCH /email/addresses/{addressId}` — Update an email address
- `DELETE /email/addresses/{addressId}` — Delete an email address
- `GET /email/addresses/{addressId}/emails` — List an address’s email
- `GET /email/addresses/{addressId}/held-emails` — List an address’s held email
- `GET /email/addresses/{addressId}/held-emails/{heldEmailId}` — Read a held email
- `POST /email/addresses/{addressId}/held-emails/{heldEmailId}/resolve` — Resolve a held email
- `GET /email/mailboxes` — List readable mailboxes
- `GET /email/mailboxes/{mailboxId}` — Get a readable mailbox
- `GET /email/mailboxes/{mailboxId}/reply-policy` — Check reply availability and limits
- `GET /email/messages` — List email messages
- `GET /email/messages/{messageId}` — Read an email message
- `GET /email/threads/{threadId}` — Read an email thread
- `GET /email/messages/{messageId}/attachments/{attachmentId}` — Download an email attachment
- `POST /email/drafts` — Draft a reply to a message
- `GET /email/drafts/{draftId}` — Read a reply draft
- `PATCH /email/drafts/{draftId}` — Replace a draft’s text and files
- `POST /email/drafts/{draftId}/reviews` — Request approval of an exact reply
- `POST /email/drafts/{draftId}/send` — Send a reply
- `GET /email/sends/{sendId}` — Read a reply receipt

## Environments

- `GET /environments` — List your connected computers

## Events

- `POST /event-subscriptions` — Subscribe to a project’s activity
- `POST /event-subscriptions/unsubscribe` — Stop a subscription

## Extraction packets

- `POST /extraction/packets` — Create an extraction packet
- `GET /extraction/packets` — List extraction packets
- `GET /extraction/packets/{packetId}` — Get an extraction packet
- `DELETE /extraction/packets/{packetId}` — Delete an extraction packet
- `POST /extraction/packets/{packetId}/uploads` — Start a file upload into an extraction packet
- `POST /extraction/packets/{packetId}/uploads/complete` — Complete a file upload into an extraction packet
- `GET /extraction/packets/{packetId}/files` — List the files of an extraction packet
- `POST /extraction/packets/{packetId}/reads` — Start a read of an extraction packet
- `GET /extraction/packets/{packetId}/reads` — List the reads of an extraction packet
- `GET /extraction/packets/{packetId}/reads/{readId}` — Get a read of an extraction packet

## Filing desk

- `GET /insurance/filing-desk/projects` — List filing projects
- `POST /insurance/filing-desk/projects` — Create a filing project
- `GET /insurance/filing-desk/projects/{id}` — Get a filing project
- `POST /insurance/filing-desk/projects/{id}/uploads` — Start uploading files for filings (filing_prep, op: upload_files)
- `POST /insurance/filing-desk/projects/{id}/uploads/{uploadId}/complete` — Complete a file upload (filing_prep, op: upload_files)
- `GET /insurance/filing-desk/projects/{id}/files` — List a filing project’s files
- `POST /insurance/filing-desk/projects/{id}/filings` — Create draft filings (filing_prep, op: create_filing)
- `GET /insurance/filing-desk/filings` — List your team’s filings in preparation (filing_prep, op: filings)
- `GET /insurance/filing-desk/filings/{id}` — Get a filing in preparation (filing_prep, op: filings)
- `PATCH /insurance/filing-desk/filings/{id}` — Update a filing in preparation
- `GET /insurance/filing-desk/filings/{id}/items` — List a filing’s items and files (filing_prep, op: files)
- `POST /insurance/filing-desk/filings/{id}/items` — Add an item to a filing
- `PATCH /insurance/filing-desk/items/{id}` — Update a filing’s item
- `POST /insurance/filing-desk/items/{id}/files` — Attach a file to a filing’s item
- `GET /insurance/filing-desk/filings/{id}/serff-differences` — Compare a filing with its SERFF draft
- `GET /insurance/filing-desk/jobs/{id}` — Get a filing job
- `POST /insurance/filing-desk/serff/jobs` — Import, refresh or stage filings in SERFF
- `GET /insurance/filing-desk/projects/{id}/filing-plan` — Plan the filings a project’s files need (filing_prep, op: create_filing)
- `GET /insurance/filing-desk/projects/{id}/filing-suggestions` — List suggested filings
- `GET /insurance/filing-desk/filings/{id}/serff-details` — Get a filing’s SERFF fields
- `PATCH /insurance/filing-desk/filings/{id}/serff-details` — Update a filing’s SERFF fields
- `POST /insurance/filing-desk/filings/{id}/pre-reviews` — Start a filing pre-review (filing_prep, op: start_review)
- `GET /insurance/filing-desk/filings/{id}/pre-reviews` — List a filing’s pre-reviews (filing_prep, op: reviews)
- `GET /insurance/filing-desk/pre-reviews/{id}` — Get a filing pre-review (filing_prep, op: reviews)
- `GET /insurance/filing-desk/pre-reviews/{id}/findings` — List pre-review findings (filing_prep, op: findings)
- `PATCH /insurance/filing-desk/findings/{id}` — Resolve a pre-review finding (filing_prep, op: update_finding)
- `POST /insurance/filing-desk/findings/{id}/apply` — Apply a finding’s suggested fix (filing_prep, op: update_finding)
- `GET /insurance/filing-desk/serff/connections` — List your SERFF connections
- `GET /insurance/filing-desk/filings/{id}/letters` — List a filing’s letters
- `POST /insurance/filing-desk/filings/{id}/letters` — Start a note, an update or an amendment
- `GET /insurance/filing-desk/letters/{id}` — Get a letter
- `PATCH /insurance/filing-desk/letters/{id}` — Edit a letter
- `PATCH /insurance/filing-desk/letter-items/{id}` — Write a reply to an objection
- `POST /insurance/filing-desk/letters/{id}/files` — Attach a file to a letter
- `POST /insurance/filing-desk/filings/{id}/amendment-changes` — Propose a change in an amendment
- `POST /insurance/filing-desk/filings/{id}/field-updates` — Propose field changes to a submitted filing
- `GET /insurance/filing-desk/filings/{id}/amendment-rows` — List what an amendment can change
- `GET /insurance/filing-desk/letters/{id}/review` — Review an amendment before staging it
- `POST /insurance/filing-desk/letters/{id}/stage` — Stage a letter in SERFF
- `GET /insurance/filing-desk/serff/unmatched` — List SERFF filings not in Filing Desk

## Filing objections

- `GET /insurance/filing-objections` — Find extracted objection letters and browse by indexed company response date (filings, op: objections)
- `GET /insurance/filing-objections/{objectionId}` — Read an extracted objection letter (filings, op: objections)

## Filings

- `POST /insurance/filings/search` — Search filings (filings, op: search)
- `GET /insurance/filings` — List catalog filings (filings, op: browse)
- `GET /insurance/filings/{filingId}` — Get a catalog filing (filings, op: get)
- `GET /insurance/filings/{filingId}/files` — List stored filing files (filings, op: documents)
- `GET /insurance/filings/{filingId}/source-documents` — List source-declared filing documents and forms
- `POST /insurance/filings/{filingId}/document-refresh` — Request a document refresh for a Florida filing
- `GET /insurance/filings/{filingId}/forms` — List extracted filing forms (filings, op: forms)
- `GET /insurance/filings/{filingId}/rate-impact` — Get extracted filing rate impact (filings, op: rate_impact)
- `GET /insurance/filings/{filingId}/forms/{id}` — Get one extracted filing form (filings, op: forms)

## Florida Market Share

- `GET /insurance/fl-mir/periods` — List Florida OIR market share periods
- `GET /insurance/fl-mir/snapshots` — List Florida OIR market share snapshot rows

## Form comparisons

- `POST /insurance/form-knowledge/validate` — Validate knowledge files
- `POST /insurance/form-comparisons` — Request a form comparison
- `GET /insurance/form-comparisons` — List form comparisons
- `GET /insurance/form-comparisons/{id}` — Get a form comparison
- `DELETE /insurance/form-comparisons/{id}` — Delete a form comparison

## GitHub Connections

- `GET /github/repositories` — Discover visible GitHub repositories and connection status
- `GET /github/repositories/{owner}/{repo}/tree` — List files and directories in a GitHub repository
- `GET /github/repositories/{owner}/{repo}/file` — Read a text file from a GitHub repository
- `GET /github/repositories/{owner}/{repo}/archive` — Download a GitHub repository archive at a ref as tar.gz
- `GET /github/repositories/{owner}/{repo}/pull-requests` — List pull requests in a GitHub repository
- `POST /github/repositories/{owner}/{repo}/pull-requests` — Commit file changes on a new branch and open a GitHub Pull Request
- `GET /github/repositories/{owner}/{repo}/pull-requests/{pullNumber}` — Get a GitHub pull request
- `GET /github/repositories/{owner}/{repo}/pull-requests/{pullNumber}/files` — List changed files and patches in a GitHub pull request
- `POST /github/repositories/{owner}/{repo}/pull-requests/{pullNumber}/comments` — Add a conversation comment on a GitHub pull request

## Groups

- `GET /groups` — List groups for sharing
- `POST /groups` — Create a group
- `GET /groups/{groupId}` — Get a group
- `PATCH /groups/{groupId}` — Change who can find a group
- `DELETE /groups/{groupId}` — Delete a group
- `GET /groups/{groupId}/members` — List the people in a group
- `PUT /groups/{groupId}/members/{userId}` — Add a person to a group
- `DELETE /groups/{groupId}/members/{userId}` — Remove a person from a group

## Insurance Types

- `GET /insurance/insurance-types` — List NAIC insurance types
- `GET /insurance/insurance-types/{toiCode}/subtypes` — List subtypes for a NAIC insurance type
- `GET /insurance/insurance-types/{id}` — Get one NAIC insurance type
- `GET /insurance/insurance-types/{toiCode}/subtypes/{id}` — Get one NAIC insurance subtype

## Jurisdictions

- `GET /insurance/managed-filings/jurisdictions` — Find jurisdictions for filing preparation
- `POST /insurance/managed-filings/jurisdictions` — Create a jurisdiction for filing preparation
- `GET /insurance/managed-filings/jurisdictions/{id}` — Get one jurisdiction for filing preparation

## LLM

- `GET /llm/models` — List language models

## Loss reviews

- `POST /insurance/loss-reviews` — Review supplied loss evidence
- `GET /insurance/loss-reviews` — List loss reviews
- `GET /insurance/loss-reviews/{id}/items` — List saved loss matters
- `GET /insurance/loss-reviews/{id}` — Get a loss review
- `DELETE /insurance/loss-reviews/{id}` — Delete a loss review

## Managed Filing Checks

- `GET /insurance/managed-filings/checks` — List filing checks
- `POST /insurance/managed-filings/checks` — Create an organization filing check
- `GET /insurance/managed-filings/checks/{checkId}` — Read a filing check
- `PATCH /insurance/managed-filings/checks/{checkId}` — Revise filing check instructions
- `POST /insurance/managed-filings/{filingId}/pre-reviews` — Start filing pre-review
- `POST /insurance/managed-filings/{filingId}/pre-reviews/{runId}/resume` — Resume an accepted filing pre-review
- `GET /insurance/managed-filings/{filingId}/pre-reviews/latest` — Read the latest filing pre-review
- `GET /insurance/managed-filings/{filingId}/pre-reviews/{runId}` — Read filing pre-review progress
- `GET /insurance/managed-filings/{filingId}/pre-review-status` — Read combined filing check status

## Managed Filings

- `GET /insurance/managed-filings/requirements` — Find supporting requirements before creating a filing
- `GET /insurance/managed-filings/requirements/{requirementId}` — Read full supporting requirement instructions
- `GET /insurance/managed-filings/{filingId}/requirements` — Find supporting requirements for an existing filing
- `GET /insurance/managed-filings/{filingId}/staging` — Check staging credentials
- `POST /insurance/managed-filings/{filingId}/serff-sync` — Sync a managed filing from SERFF
- `GET /insurance/managed-filings/{filingId}/history` — Read a filing's regulatory history
- `GET /insurance/managed-filings` — List accessible filings
- `POST /insurance/managed-filings` — Create a filing
- `GET /insurance/managed-filings/{filingId}` — Read a filing Record
- `PATCH /insurance/managed-filings/{filingId}` — Edit working filing details
- `GET /insurance/managed-filings/{filingId}/items` — List filing items
- `POST /insurance/managed-filings/{filingId}/items` — Attach a document to a working filing
- `GET /insurance/managed-filings/{filingId}/items/{itemId}` — Get one filing item
- `PATCH /insurance/managed-filings/{filingId}/items/{itemId}` — Edit or replace a working document reference
- `DELETE /insurance/managed-filings/{filingId}/items/{itemId}` — Remove a working filing item
- `GET /insurance/managed-filings/{filingId}/comments` — List filing comments
- `POST /insurance/managed-filings/{filingId}/comments` — Add a filing comment or reply
- `GET /insurance/managed-filings/{filingId}/comments/{commentId}` — Get one filing comment
- `PATCH /insurance/managed-filings/{filingId}/comments/{commentId}` — Edit a comment or update its discussion
- `POST /insurance/managed-filings/{filingId}/uploads` — Upload a filing document
- `POST /insurance/managed-filings/{filingId}/uploads/complete` — Confirm a filing document upload

## Managed Products

- `GET /insurance/managed-filings/products` — Find products for filing preparation
- `POST /insurance/managed-filings/products` — Create a product for filing preparation
- `GET /insurance/managed-filings/products/{id}` — Get one product for filing preparation

## Market raters

- `GET /insurance/rating-programs` — List market raters
- `GET /insurance/rating-programs/{id}` — Get a market rater
- `GET /insurance/rating-programs/{id}/versions/{version}/contract` — Get the input and output schemas of a market rater version
- `POST /insurance/rating-programs/{id}/rate` — Rate a submission with the latest version of a market rater
- `POST /insurance/rating-programs/{id}/versions/{version}/rate` — Rate a submission with a market rater version
- `POST /insurance/rating-programs/plan` — Plan the next question for market rater versions
- `POST /insurance/rating-programs/match` — Match a said or read answer to a planning question
- `POST /insurance/rating-programs/search` — Search the answers of a planning question
- `GET /insurance/rating-programs/{id}/lists/{name}` — Search a long list of the latest version of a market rater
- `GET /insurance/rating-programs/{id}/versions/{version}/lists/{name}` — Search a long list of a market rater version
- `GET /insurance/rating-programs/{id}/versions` — List market rater versions
- `GET /insurance/rating-programs/{id}/versions/{version}` — Get a market rater version
- `GET /insurance/rating-programs/{id}/versions/{version}/download` — Download a market rater version
- `GET /insurance/rating-programs/{id}/versions/{version}/manual-file` — Read a rating manual file
- `GET /insurance/rating-programs/{id}/versions/{version}/export` — Export a rating manual file
- `GET /insurance/rating-programs/{id}/contract` — Get the input and output schemas of a market rater
- `GET /insurance/rating-programs/{id}/download` — Download a market rater
- `GET /insurance/rating-programs/{id}/manual-file` — Read a rating manual file of a market rater
- `GET /insurance/rating-programs/{id}/export` — Export a rating manual file of a market rater
- `GET /insurance/rating-programs/{id}/editions` — List a market rater’s editions

## MGAs

- `GET /insurance/mgas` — List MGAs
- `GET /insurance/mgas/{id}` — Get an MGA

## NAIC statutory data

- `GET /insurance/carriers/{carrierId}/state-results` — List a carrier’s state results
- `GET /insurance/carriers/{carrierId}/state-results/{id}` — Get a carrier state result
- `GET /insurance/carriers/{carrierId}/financials` — Get a carrier’s annual financial totals
- `GET /insurance/carriers/{carrierId}/line-results` — List a carrier’s line results
- `GET /insurance/carriers/{carrierId}/line-results/{id}` — Get a carrier line result
- `GET /insurance/carriers/{carrierId}/state-licenses` — List a carrier’s state license observations
- `GET /insurance/carriers/{carrierId}/state-licenses/{id}` — Get a carrier state license observation
- `GET /insurance/carriers/{carrierId}/loss-development/interrogatories` — Get a carrier’s Schedule P interrogatories
- `GET /insurance/carriers/{carrierId}/loss-development` — List a carrier’s Schedule P loss development rows
- `GET /insurance/carriers/{carrierId}/loss-development/{id}` — Get a carrier Schedule P loss development row

## Objections

- `POST /objections/{id}/triage` — Triage an objection
- `GET /objections/{id}/triage/{requestId}` — Read objection triage progress
- `GET /objections/{id}` — Get a workspace objection
- `PATCH /objections/{id}` — Edit a workspace objection
- `DELETE /objections/{id}` — Remove a workspace objection
- `GET /objections/{id}/items/{itemId}` — Get an objection item
- `PATCH /objections/{id}/items/{itemId}` — Edit an objection item or response draft
- `DELETE /objections/{id}/items/{itemId}` — Remove an objection item
- `POST /objections/{id}/items` — Add a regulator request to an objection
- `GET /objections/{id}/items` — List the requests in a workspace objection
- `POST /objections/{id}/uploads` — Upload an objection document
- `POST /objections/{id}/uploads/complete` — Confirm an objection document upload
- `GET /objections/{id}/documents` — List documents attached to an objection
- `POST /objections/{id}/documents` — Attach an existing file to an objection
- `DELETE /objections/{id}/documents/{fileId}` — Remove a document from an objection
- `GET /objections/{id}/items/{itemId}/comments` — Read an objection item discussion timeline
- `POST /objections/{id}/items/{itemId}/comments` — Comment or reply on an objection item
- `GET /objections/{id}/items/{itemId}/comments/{commentId}` — Get one objection item comment
- `PATCH /objections/{id}/items/{itemId}/comments/{commentId}` — Edit a comment or resolve its discussion
- `GET /insurance/managed-filings/{filingId}/objections` — List workspace objections on a filing
- `POST /insurance/managed-filings/{filingId}/objections` — Record an objection letter on a managed filing

## OSHA

- `GET /insurance/employers/match` — Match an employer
- `GET /insurance/employers/{employerId}` — Get an employer
- `GET /insurance/employers/{employerId}/sites` — List an employer’s sites
- `GET /insurance/employers/{employerId}/sites/{siteId}` — Get an employer’s site
- `GET /insurance/employers/{employerId}/events` — List an employer’s events
- `GET /insurance/employers/{employerId}/osha-profile` — Get an employer’s OSHA profile
- `GET /insurance/osha/300a-summaries` — List OSHA Form 300A summaries
- `GET /insurance/osha/300a-summaries/{id}` — Get an OSHA Form 300A summary
- `GET /insurance/osha/case-details` — List OSHA case details
- `GET /insurance/osha/case-details/{id}` — Get an OSHA case detail
- `GET /insurance/osha/severe-injury-reports` — List OSHA severe injury reports
- `GET /insurance/osha/severe-injury-reports/{id}` — Get an OSHA severe injury report
- `GET /insurance/osha/inspections` — List OSHA inspections
- `GET /insurance/osha/inspections/{activityNr}` — Get an OSHA inspection
- `GET /insurance/osha/inspections/{activityNr}/violations` — List an inspection’s violations
- `GET /insurance/osha/inspections/{activityNr}/violations/{citationId}` — Get a violation
- `GET /insurance/osha/inspections/{activityNr}/violations/{citationId}/events` — List a violation’s history
- `GET /insurance/osha/inspections/{activityNr}/related-activities` — List an inspection’s related activities
- `GET /insurance/osha/accidents` — List OSHA accident investigations
- `GET /insurance/osha/accidents/{summaryNr}` — Get an OSHA accident investigation
- `GET /insurance/osha/accidents/{summaryNr}/injuries` — List an accident’s injured workers
- `GET /insurance/osha/search` — Search OSHA narratives
- `GET /insurance/osha/incidence-rates` — Get OSHA incidence rates for an industry

## People

- `GET /people` — List the people on the org chart
- `POST /people` — Add a person to the org chart
- `POST /people/changes` — Make many changes to the org chart
- `GET /people/{id}` — Get one person on the org chart
- `PATCH /people/{id}` — Change a person on the org chart
- `DELETE /people/{id}` — Remove a person from the org chart

## Phone

- `GET /phone/lines` — Find the first accessible phone line
- `GET /phone/accessible-lines` — List all accessible phone lines
- `GET /phone/lines/{lineId}` — Get a phone line
- `POST /phone/lines/{lineId}/previews` — Preview a text or call
- `GET /phone/line-configuration` — Inspect the workspace phone configuration
- `GET /phone/conversations` — List text conversations for a phone line
- `GET /phone/conversations/{conversationId}` — Read a text conversation
- `GET /phone/conversations/{conversationId}/messages` — List messages in a text conversation
- `GET /phone/messages/{messageId}` — Read a text message
- `GET /phone/messages/{messageId}/attachments/{attachmentId}` — Inspect a verified text attachment
- `GET /phone/messages/{messageId}/attachments/{attachmentId}/content` — Download verified text attachment bytes
- `POST /phone/text-drafts` — Create an outbound SMS or MMS draft
- `GET /phone/text-drafts/{draftId}` — Read a text draft
- `PATCH /phone/text-drafts/{draftId}` — Update a text draft
- `POST /phone/text-drafts/{draftId}/reviews` — Request signed-in review for a text draft
- `POST /phone/text-drafts/{draftId}/send` — Dispatch an approved text draft
- `GET /phone/text-sends/{sendId}` — Read a text send receipt

## Phone calls

- `POST /phone/call-requests` — Prepare an immutable outbound call request
- `GET /phone/call-requests/{requestId}` — Read a prepared outbound call request
- `POST /phone/call-requests/{requestId}/reviews` — Request signed-in approval for a call request
- `POST /phone/call-requests/{requestId}/dial` — Dial an outbound call request
- `GET /phone/calls` — List phone calls for a line
- `GET /phone/calls/{callId}` — Inspect a phone call
- `POST /phone/calls/{callId}/transfers` — Initiate a warm transfer for a connected call
- `POST /phone/calls/{callId}/end` — End an active phone call
- `GET /phone/calls/{callId}/artifacts` — List evidence artifacts for a phone call
- `GET /phone/calls/{callId}/artifacts/{artifactId}` — Inspect one call evidence artifact
- `GET /phone/calls/{callId}/artifacts/{artifactId}/text` — Read an inline call transcript or AI summary

## Policy Desk

- `PUT /policy-desk/requests/{requestId}/assignee` — Assign a Policy Desk request

## Procedure runs

- `POST /procedures/runs` — Start a procedure run (procedures, op: run)
- `GET /procedures/runs` — List procedure runs (procedures, op: runs, action: list)
- `POST /procedures/runs/search` — Search procedure runs (procedures, op: runs, action: list)
- `GET /procedures/runs/{runId}` — Get a procedure run (procedures, op: runs, action: get)
- `POST /procedures/runs/{runId}/cancel` — Cancel a procedure run (procedures, op: runs, action: cancel)
- `GET /procedures/runs/{runId}/browsers/{namespace}/preview` — Get preview or replay metadata for a procedure run browser
- `DELETE /procedure-runs/{runId}` — Delete a finished procedure run (Deprecated; works until at least 2027-03-01)

## Procedure tasks

- `GET /procedures/tasks` — List procedure tasks (procedures, op: tasks, action: list)
- `GET /procedures/tasks/{taskId}` — Get a procedure task (procedures, op: tasks, action: get)
- `POST /procedures/tasks/{taskId}/submissions` — Answer a procedure task (procedures, op: tasks, action: respond)

## Procedure triggers

- `POST /procedures/triggers` — Create a procedure trigger (procedures, op: triggers, action: create)
- `GET /procedures/triggers` — List procedure triggers (procedures, op: triggers, action: list)
- `GET /procedures/triggers/{id}` — Get a procedure trigger (procedures, op: triggers, action: get)
- `PUT /procedures/triggers/{id}` — Replace a procedure trigger’s spec (procedures, op: triggers, action: update)
- `DELETE /procedures/triggers/{id}` — Delete a procedure trigger (procedures, op: triggers, action: delete)
- `POST /procedures/triggers/{id}/enable` — Enable a procedure trigger (procedures, op: triggers, action: enable)
- `POST /procedures/triggers/{id}/disable` — Disable a procedure trigger (procedures, op: triggers, action: disable)
- `POST /procedures/triggers/{id}/run-now` — Run a procedure trigger now

## Procedures

- `POST /procedures/procedures/check` — Check procedure source and mocked tests (procedures, op: author, action: check)
- `POST /procedures/procedures` — Publish a procedure version (procedures, op: author, action: publish)
- `GET /procedures/procedures` — List procedures (procedures, op: list)
- `GET /procedures/procedures/{procedureId}` — Get a procedure (procedures, op: get)
- `GET /procedures/procedures/{procedureId}/versions` — List a procedure’s versions (procedures, op: author, action: versions)
- `GET /procedures/procedures/{procedureId}/versions/{version}` — Get a procedure version (procedures, op: get)
- `GET /procedures/procedures/{procedureId}/versions/{version}/source` — Read the retained source and tests for one procedure version (procedures, op: get, includeSource: true)
- `POST /procedures/procedures/{procedureId}/live` — Set a procedure’s live version (procedures, op: author, action: promote)
- `POST /procedures/ownership/recover` — Recover procedure ownership after a member leaves
- `GET /procedures/installations` — List the procedures installed in a project (procedures, op: installs, action: list)
- `PUT /procedures/installations/{procedureId}` — Install a procedure in a project (procedures, op: installs, action: add)
- `DELETE /procedures/installations/{procedureId}` — Remove a procedure from a project (procedures, op: installs, action: remove)

## Product timelines

- `GET /insurance/products/{productId}/timeline` — Get a product's timeline
- `GET /insurance/products/{productId}/timeline/digest` — Get a digest of a product's timeline

## Product types

- `GET /insurance/types` — List shared type definitions
- `GET /insurance/types/{typeId}` — Get a shared type definition

## Products

- `GET /insurance/product-access` — Get the products you have access to
- `GET /insurance/product-lines` — List the lines of business products use
- `GET /insurance/products` — List products
- `GET /insurance/products/{id}` — Get a product
- `GET /insurance/products/{productId}/availability/{state}/filings` — List recorded product filings in a state
- `GET /insurance/products/{productId}/availability/{state}/uw-manuals` — Get recorded product underwriting manuals in a state
- `GET /insurance/products/{productId}/availability/{state}/rate-manuals` — Get recorded product rate manuals in a state
- `GET /insurance/products/{productId}/availability/{state}/forms` — Get recorded product forms in a state
- `GET /insurance/products/{productId}/availability/{state}/marketing` — Get recorded product marketing in a state
- `GET /insurance/products/{productId}/resources` — List associated product resources
- `GET /insurance/products/{productId}/resources/{resourceId}` — Get an associated product resource
- `GET /insurance/products/{productId}/rating-plan-requests` — List your organization's rating plan requests for a product
- `POST /insurance/products/{productId}/rating-plan-requests` — Request rating plans for product states
- `GET /insurance/products/{productId}/catalog-requests` — Get your organization's catalog request for a product
- `POST /insurance/products/{productId}/catalog-requests` — Ask Effective to catalogue a product
- `GET /insurance/products/{productId}/availability/{state}/rating-programs` — List which rating program versions rate a product in a state

## Projects

- `GET /projects` — List projects (projects, op: list)
- `POST /projects` — Create a project (projects, op: create)
- `GET /projects/{projectId}` — Get a project (projects, op: get)
- `PATCH /projects/{projectId}` — Change a project (projects, op: update)
- `GET /projects/{projectId}/tool-calls` — Read a project’s tool call log
- `GET /projects/{projectId}/tools/search` — Search project app and connected MCP tools
- `POST /projects/{projectId}/tools/call` — Call a project app or connected MCP tool
- `POST /projects/{projectId}/archive` — Archive a project (projects, op: archive)
- `POST /projects/{projectId}/restore` — Restore an archived project (projects, op: restore)
- `GET /projects/{projectId}/memories` — List a project’s memory (projects, op: memory, action: list)
- `GET /projects/{projectId}/memories/{slug}` — Read one project memory (projects, op: memory, action: get)
- `PUT /projects/{projectId}/memories/{slug}` — Save a project memory (projects, op: memory, action: save)
- `DELETE /projects/{projectId}/memories/{slug}` — Delete a project memory (projects, op: memory, action: delete)
- `GET /projects/{projectId}/resources` — List a project’s linked resources (projects, op: resources, action: list)
- `PUT /projects/{projectId}/resources/{resource}` — Link a resource to a project (projects, op: resources, action: link)
- `DELETE /projects/{projectId}/resources/{resource}` — Unlink a resource from a project (projects, op: resources, action: unlink)
- `GET /projects/{projectId}/tasks` — List a project’s tasks (projects, op: tasks, action: list)
- `POST /projects/{projectId}/tasks` — Create a task in a project (projects, op: tasks, action: create)
- `GET /projects/{projectId}/activity` — List what happened in a project (projects, op: activity)
- `GET /projects/{projectId}/tasks/{taskId}` — Read a project task
- `PATCH /projects/{projectId}/tasks/{taskId}` — Update a project task (projects, op: tasks, action: update)
- `PUT /projects/{projectId}/tasks/{taskId}/assignees/{principal}` — Assign a project task (projects, op: tasks, action: update)
- `DELETE /projects/{projectId}/tasks/{taskId}/assignees/{principal}` — Unassign a project task
- `GET /projects/{projectId}/tasks/{taskId}/comments` — List a task’s comments (projects, op: tasks, action: comments)
- `POST /projects/{projectId}/tasks/{taskId}/comments` — Comment on a task (projects, op: tasks, action: comment)
- `POST /projects/{projectId}/tasks/{taskId}/links` — Link two tasks
- `DELETE /projects/{projectId}/tasks/{taskId}/links/{linkId}` — Remove a task link
- `GET /projects/{projectId}/task-statuses` — List a project’s task statuses
- `PUT /projects/{projectId}/task-statuses` — Replace a project’s task statuses
- `GET /projects/{projectId}/agents` — List the agents in a project (projects, op: agents, action: list)
- `POST /projects/{projectId}/agents` — Register your agent in a project (projects, op: agents, action: register)
- `PATCH /projects/{projectId}/agents/{agentId}` — Change an agent in a project (projects, op: agents, action: update)
- `DELETE /projects/{projectId}/agents/{agentId}` — Remove an agent from a project (projects, op: agents, action: remove)
- `GET /tasks` — List tasks across projects (projects, op: tasks)

## Public links

- `GET /artifacts/{artifactId}/public-links` — List a file’s public links (artifacts, op: public_links)
- `GET /public-links/{id}` — Get a public link
- `DELETE /public-links/{id}` — Revoke a public link
- `POST /public-link-requests` — Ask for a public link to a file (artifacts, op: share_publicly)
- `GET /public-link-requests/{id}` — Get a request for a public link

## Rater rebuilds

- `POST /insurance/rater-rebuilds` — Create a draft rater rebuild
- `GET /insurance/rater-rebuilds` — List rater rebuilds
- `PATCH /insurance/rater-rebuilds/{id}` — Set a rater rebuild’s circulars and worked cases
- `GET /insurance/rater-rebuilds/{id}` — Get a rater rebuild
- `POST /insurance/rater-rebuilds/{id}/build` — Build a rater rebuild
- `GET /insurance/rater-rebuilds/{id}/versions/{name}` — Get one version of a rater rebuild
- `POST /insurance/rater-rebuilds/{id}/finish` — Finish a rater rebuild
- `POST /insurance/rater-rebuilds/{id}/stop` — Stop a rater rebuild
- `POST /insurance/rater-rebuilds/{id}/versions` — Ask for a new version of a rater rebuild
- `POST /insurance/rater-rebuilds/{id}/decisions` — Answer a decision item of a rater rebuild’s current version
- `GET /insurance/rebuild-guidelines` — List rebuild guidelines

## Records

- `GET /records/types` — List record types
- `GET /records/types/{type}` — Get a record type
- `POST /records/search` — Search records and their documents
- `POST /records/submissions/cleanup` — Preview or confirm the deletion of submission records
- `GET /records/custom-types` — List custom record types
- `POST /records/custom-types` — Define a custom record type
- `GET /records/custom-types/{type}` — Get a custom record type
- `PATCH /records/custom-types/{type}` — Change a custom record type
- `DELETE /records/custom-types/{type}` — Delete a custom record type
- `GET /records/custom-types/{type}/grants` — Get the projects that use a custom record type
- `PUT /records/custom-types/{type}/grants` — Replace the projects that use a custom record type
- `GET /records/{type}` — List records of a type
- `POST /records/{type}` — Create a record
- `GET /records/{type}/{id}` — Get a record
- `PATCH /records/{type}/{id}` — Update a record
- `DELETE /records/{type}/{id}` — Delete a record
- `GET /records/{type}/{id}/documents` — List a record’s documents
- `POST /records/{type}/{id}/documents/attach` — Attach a file to a record
- `POST /records/{type}/{id}/documents/copy` — Copy a file into a record’s documents
- `PATCH /records/{type}/{id}/documents/{artifactId}` — Rename one of a record’s documents
- `DELETE /records/{type}/{id}/documents/{artifactId}` — Detach a file from a record
- `GET /records/{type}/{id}/documents/{artifactId}/download` — Download one of a record’s documents
- `GET /records/{type}/{id}/history` — List a record’s history
- `GET /records/{type}/{id}/relationships/{relationshipKey}` — List the records related to a record
- `POST /records/{type}/import` — Import records of a custom type
- `GET /records/{type}/{id}/comments` — List a record’s comments
- `POST /records/{type}/{id}/comments` — Comment on a record
- `GET /projects/{projectId}/record-bots` — List a project’s record bots
- `POST /projects/{projectId}/record-bots` — Create a record bot
- `DELETE /projects/{projectId}/record-bots/{botId}` — Revoke a record bot
- `POST /projects/{projectId}/record-search-rebuilds` — Rebuild the search of a project’s records
- `GET /projects/{projectId}/record-type-grants` — List a project’s record type grants
- `PUT /projects/{projectId}/record-type-grants/{type}` — Set a project’s grant on a record type
- `DELETE /projects/{projectId}/record-type-grants/{type}` — Revoke a project’s grant on a record type
- `PUT /projects/{projectId}/record-types/{type}` — Register a built-in record type in a project
- `DELETE /projects/{projectId}/record-types/{type}` — Unregister a built-in record type from a project

## Regulatory documents

- `GET /insurance/regulatory-documents` — Find regulatory documents
- `GET /insurance/regulatory-documents/{documentId}` — Get a regulatory document
- `GET /insurance/regulatory-documents/{documentId}/text` — Read a regulatory document's text in chunks
- `GET /insurance/regulatory-documents/{documentId}/references` — List citations out of or into a regulatory document
- `GET /insurance/regulatory-requirements` — List form checklist requirements across states
- `GET /insurance/regulatory-requirements/{requirementId}` — Get a form checklist requirement

## SERFF Imports

- `POST /insurance/serff-import-sessions` — Open your SERFF import conversation
- `GET /insurance/serff-import-items/{id}/uploaded-document` — Recover a document uploaded by a SERFF import
- `POST /insurance/serff-import-items` — Save selected SERFF filings for import
- `GET /insurance/serff-import-items` — List your saved import selections
- `GET /insurance/serff-import-items/{id}` — Read a saved import selection
- `PATCH /insurance/serff-import-items/{id}` — Edit your saved import selection
- `POST /insurance/serff-import-items/{id}/cancel` — Cancel a pending import selection
- `POST /insurance/serff-import-items/{id}/retry` — Restore a cancelled import selection

## SERFF Insurance Types

- `GET /insurance/serff-insurance-types/combinations` — List current SERFF TOI/sub-TOI combinations
- `GET /insurance/serff-insurance-types/combinations/{combinationId}` — Get a current SERFF TOI/sub-TOI combination

## Sessions

- `POST /sessions` — Start a session with the Effective agent (agent, op: start)
- `GET /sessions` — List sessions (agent, op: sessions)
- `GET /sessions/{id}` — Read a session (agent, op: sessions)
- `POST /sessions/{id}/move` — Move a session into a project
- `POST /sessions/{id}/messages` — Send a message to a session (agent, op: send)
- `GET /sessions/{id}/messages` — List the conversation (agent, op: messages)
- `GET /sessions/{id}/messages/{messageId}` — Read a sent message and its reply (agent, op: reply)
- `POST /sessions/{id}/messages/{messageId}/cancel` — Cancel a session message (agent, op: cancel)
- `POST /sessions/{id}/messages/{messageId}/user-input` — Answer the agent’s questions (agent, op: respond)
- `GET /sessions/{id}/files` — List files the agent produced (agent, op: files)

## Sign-offs

- `POST /signoffs` — Ask the user to sign off on an action
- `GET /signoffs/{id}` — Get a sign-off

## Skills

- `POST /skills/publications` — Publish a complete immutable team, project or personal skill
- `GET /skills/{skillId}/snapshot` — Download an editable team, project or personal skill snapshot
- `DELETE /skills/{skillId}` — Delete a published team, project or personal skill
- `GET /skills/{skillId}` — Get skill metadata and file manifest
- `GET /skills` — List available skills
- `GET /skills/{skillId}/file` — Read one file of a skill
- `GET /skills/{skillId}/bundle` — Download a skill for local agents

## Slack

- `GET /slack/me/conversations` — List my Slack conversations
- `GET /slack/me/conversations/{conversationId}/messages` — Read messages in one of my Slack conversations
- `GET /slack/me/conversations/{conversationId}/messages/{ts}/replies` — Read a thread in one of my Slack conversations
- `GET /slack/channels` — List accessible Slack channels
- `GET /slack/channels/{channelId}/messages` — List messages in a Slack channel
- `POST /slack/channels/{channelId}/messages` — Post a message to a Slack channel
- `GET /slack/channels/{channelId}/messages/{ts}/replies` — List replies in a Slack message thread
- `GET /slack/users` — List Slack workspace users
- `GET /slack/users/{userId}` — Get a Slack workspace user profile

## Underwriting submissions

- `POST /insurance/underwriting/submissions` — Create an underwriting submission
- `GET /insurance/underwriting/submissions` — List underwriting submissions
- `GET /insurance/underwriting/submissions/metrics` — Get what a program’s admin pane measures of several submissions
- `GET /insurance/underwriting/submissions/{submissionId}` — Get an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/uploads` — Upload a file to an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/uploads/complete` — Confirm a file upload to an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/messages` — Add a message to an underwriting submission
- `GET /insurance/underwriting/submissions/{submissionId}/documents` — List an underwriting submission’s documents
- `POST /insurance/underwriting/submissions/{submissionId}/documents` — Add files to an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/extractions` — Start an extraction of an underwriting submission’s documents
- `GET /insurance/underwriting/submissions/{submissionId}/extractions/{extractionId}` — Get an extraction of an underwriting submission
- `GET /insurance/underwriting/submissions/{submissionId}/extractions/{extractionId}/contract` — Get the contract an extraction was checked against
- `GET /insurance/underwriting/submissions/{submissionId}/extractions/{extractionId}/run` — Get the run behind an extraction
- `GET /insurance/underwriting/submissions/{submissionId}/metrics` — Get what a program’s admin pane measures of a submission
- `POST /insurance/underwriting/submissions/{submissionId}/resend` — Resend an underwriting submission as new
- `POST /insurance/underwriting/submissions/{submissionId}/values` — Set the underwriter’s values on an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/quotes` — Quote an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/quotes/{name}/document` — Generate a quote’s document
- `POST /insurance/underwriting/submissions/{submissionId}/bind` — Bind a quote of an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/decline` — Decline an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/withdraw` — Withdraw an underwriting submission
- `POST /insurance/underwriting/submissions/{submissionId}/signoffs` — Sign off a rule of an underwriting submission
- `GET /insurance/underwriting/programs/{programId}/readiness` — Check an underwriting program is ready for the API
- `GET /insurance/underwriting/programs/{programId}/extraction-config` — Get how a program’s submissions are extracted
- `PUT /insurance/underwriting/programs/{programId}/extraction-config` — Set how a program’s submissions are extracted
- `GET /insurance/underwriting/submissions/{submissionId}/correspondence` — List a submission’s email correspondence
- `GET /insurance/underwriting/submissions/{submissionId}/correspondence/{emailId}` — Read an email on a submission
- `POST /insurance/underwriting/submissions/{submissionId}/correspondence/replies` — Send a reply on a submission’s email thread
- `POST /insurance/underwriting/submissions/{submissionId}/correspondence/drafts` — Draft a reply on a submission’s email thread
- `PATCH /insurance/underwriting/submissions/{submissionId}/correspondence/drafts/{emailId}` — Change a reply draft’s text
- `POST /insurance/underwriting/submissions/{submissionId}/correspondence/drafts/{emailId}/send` — Send a reply draft

## Underwriting test cases

- `GET /insurance/underwriting/programs/{programId}/test-cases` — List a program’s test cases
- `POST /insurance/underwriting/programs/{programId}/test-cases` — Add a test case
- `PATCH /insurance/underwriting/programs/{programId}/test-cases/{caseId}` — Rename a test case or say what it should be decided as
- `DELETE /insurance/underwriting/programs/{programId}/test-cases/{caseId}` — Remove a test case
- `POST /insurance/underwriting/programs/{programId}/test-cases/runs` — Start a run of a program’s test cases
- `GET /insurance/underwriting/programs/{programId}/test-cases/runs` — List a program’s runs
- `GET /insurance/underwriting/programs/{programId}/test-cases/runs/{runId}` — Read a run and its results
- `POST /insurance/underwriting/programs/{programId}/test-cases/runs/{runId}/cancel` — Cancel a run
- `POST /insurance/underwriting/programs/{programId}/test-cases/runs/{runId}/accept` — Make a run the cases’ baseline

## Users

- `GET /users/me` — Get current user
- `POST /users/invitations` — Invite a person to the workspace
- `GET /users/invitations` — List pending invitations
- `POST /users/invitations/{userId}/resend` — Send an invitation email again
- `DELETE /users/invitations/{userId}` — Revoke a pending invitation
- `GET /users/members` — List workspace members with their roles
- `GET /users/members/{userId}` — Get a workspace member with their role
- `PATCH /users/members/{userId}` — Change a member’s role
- `DELETE /users/members/{userId}` — Remove a member from the workspace
- `GET /users` — List organization users
- `PATCH /users/{id}` — Set or clear a workspace member’s display-name override

## Vault

- `POST /vault/folder/count` — Count entries in a Vault folder
- `POST /vault/folder/list` — List visible entries in a Vault folder (artifacts, op: browse)

## Views

- `GET /customization/slots` — The slot catalog
- `GET /customization/slots/{slot}/versions/{version}/declarations` — A slot version's declaration file
- `POST /customization/checks` — Check view source without storing it
- `GET /customization/publication-requests` — List publication requests
- `GET /customization/publication-requests/{request}` — Review a publication request
- `POST /customization/publication-requests/{request}/decision` — Approve or decline a publication request
- `GET /customization/lineups` — List the organization's lineups
- `PUT /customization/lineups/{desk}/{slot}` — Set a slot's lineup on a desk
- `GET /customization/live` — A desk's live views for its slots
- `POST /customization/view-reports` — Report how views ran on a desk page
- `GET /customization/bundles/{digest}` — A bundle by digest
- `POST /customization/views` — Create a view
- `GET /customization/views` — List the organization's views
- `GET /customization/views/{view}` — Read a view
- `DELETE /customization/views/{view}` — Delete an unpublished view
- `POST /customization/views/{view}/versions` — Upload a version
- `GET /customization/views/{view}/versions` — List a view's versions
- `GET /customization/views/{view}/publications` — List a view's history
- `GET /customization/views/{view}/versions/{version}` — Read a version
- `POST /customization/views/{view}/publication-requests` — Ask for publication
- `PUT /customization/views/{view}/publication` — Publish a version
- `DELETE /customization/views/{view}/publication` — Unpublish a view
- `GET /customization/views/{view}/versions/{version}/preview` — Preview a stored version

## Webhooks

- `POST /webhook-endpoints` — Create a webhook endpoint
- `GET /webhook-endpoints` — List webhook endpoints
- `GET /webhook-endpoints/{id}` — Read a webhook endpoint
- `PATCH /webhook-endpoints/{id}` — Update a webhook endpoint
- `DELETE /webhook-endpoints/{id}` — Delete a webhook endpoint
- `POST /webhook-endpoints/{id}/test` — Send a test event

## Your programs

- `GET /rsl/{id}/logs/{log}` — Get a log
- `POST /rsl/{id}/logs/{log}` — Open a log
- `POST /rsl/{id}/logs/{log}/commands` — Write to a log
- `POST /rsl/{id}/logs/{log}/preview` — Preview a write to a log
- `GET /rsl/{id}/logs/{log}/status` — Get the status of a log
- `GET /rsl/{id}/logs/{log}/answers` — Get the answers in a log
- `GET /rsl/{id}/logs/{log}/entries` — List the entries of a log
- `POST /rsl/{id}/logs/{log}/receipts` — Record a receipt on a log
- `GET /rsl/{id}/logs/{log}/receipts` — List the receipts on a log
- `GET /rsl/{id}/logs/{log}/refusals` — List the refused writes to a log
- `GET /rsl/{id}/logs` — List a program’s logs
- `GET /rsl-logs` — List logs across your programs
- `GET /rsl-operations` — List how your guideline programs run
- `GET /rsl/{id}/roles` — Get who holds the program’s roles
- `PUT /rsl/{id}/roles` — Replace who holds the program’s roles
- `GET /rsl` — List programs
- `GET /rsl/{id}` — Get a program
- `POST /rsl/{id}/uploads` — Upload a program bundle
- `POST /rsl/{id}/releases` — Release an uploaded program bundle
- `GET /rsl/{id}/releases` — List program releases
- `GET /rsl/{id}/releases/{releaseVersion}` — Get a program release
- `GET /rsl/{id}/releases/{releaseVersion}/download` — Download a program release bundle
- `GET /rsl/{id}/releases/{releaseVersion}/tables/{table}/keys` — List the keys of a table in a program release
- `GET /rsl/{id}/releases/{releaseVersion}/contract` — Get the contract of a program release
- `POST /rsl/{id}/releases/{releaseVersion}/evaluate` — Evaluate a program release
- `GET /rsl/{id}/releases/{releaseVersion}/{alias}/contract` — Get the contract of a used rater of a program release
- `POST /rsl/{id}/releases/{releaseVersion}/{alias}/evaluate` — Evaluate a used rater of a program release
- `GET /rsl/{id}/contract` — Get the contract of a program’s latest release
- `POST /rsl/{id}/evaluate` — Evaluate a program’s latest release
- `GET /rsl/{id}/{alias}/contract` — Get the contract of a used rater of a program’s latest release
- `POST /rsl/{id}/{alias}/evaluate` — Evaluate a used rater of a program’s latest release

## Your raters

- `GET /insurance/raters/{id}/executions` — List rater executions
- `GET /insurance/raters/{id}/executions/{executionId}` — Get a saved rater execution
- `GET /insurance/raters` — List raters
- `GET /insurance/raters/{id}` — Get a rater
- `POST /insurance/raters/{id}/bundles` — Upload a rater bundle
- `POST /insurance/raters/{id}/releases` — Release an uploaded rater bundle
- `GET /insurance/raters/{id}/releases` — List rater releases
- `GET /insurance/raters/{id}/releases/{releaseVersion}/contract` — Get the input and output schemas of a rater release
- `POST /insurance/raters/{id}/rate` — Rate a submission with a rater’s latest release
- `POST /insurance/raters/{id}/releases/{releaseVersion}/rate` — Rate a submission with a rater release
- `GET /insurance/raters/{id}/releases/{releaseVersion}` — Get a rater release
- `GET /insurance/raters/{id}/releases/{releaseVersion}/download` — Download a rater release bundle
