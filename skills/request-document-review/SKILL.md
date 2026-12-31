---
name: request-document-review
description: Put a plan, spec, or design doc into Markdown Review and get it approved by people. Use when the user wants a document reviewed, approved, or shared for feedback in Markdown Review.
---

# Request a document review

Use the tools of the `cogindo-markdown-review` MCP server. If they are missing or ask for a sign-in, tell the user to connect the server in Cursor's settings first.

1. Create the document with `create_document`. If it already exists there, find it with `search_documents` and change it with `edit_document` instead. Give the user the link.
2. Call `request_review` with the people or teams the user named. Reviewers are optional unless the user asks for mandatory ones. If it is unclear who should review, ask. Never guess reviewers, because they get a notification.
3. Call `wait_for_review`. While it returns `pending`, call it again, unless the user wants to continue without the review.
4. If changes are requested, follow the `address-review-feedback` skill, then request the review again.
5. Once the document is approved, tell the user and continue with the work that depended on it.

Do not start work that depends on the approval before it is given, unless the user says so. Only people can vote.
