# Review Inputs

Feedback arrives as GitHub issues, comments on the published Topic Reference,
meeting discussion, and comments on generated Word or HTML documents. None of
it changes the Topic Reference until it is adjudicated into `content/`.

- **GitHub issues** are the preferred record. Link the issue from the working
  decision or content change it produced.
- **InteropHub discussion notes and meeting feedback** are summarized as a
  GitHub issue, or, when several points arrive together, in a dated file here
  such as `2026-11-15-community-call.md`. Record the substance and source, not
  personal details.
- **Comments made on the web guide** are downloaded as JSON and turned into a
  dated review record with
  `python process/tools/import_guide_comments.py <files>`.
- **Comments in generated documents** are transcribed the same way. Do not edit
  the generated document as if it were source.

Current review records:

- [2026-10-29-v0.1-drafting-notes.md](2026-10-29-v0.1-drafting-notes.md):
  where the version 0.1 text came from and the choices made in drafting it.
- [2026-11-10-v0.2-rebaseline.md](2026-11-10-v0.2-rebaseline.md):
  what version 0.2.0 changed, and what it left for later.
- [2026-11-18-v0.4-revision-proposal.md](2026-11-18-v0.4-revision-proposal.md):
  proposed edits for version 0.4.0 from an email review and the open web
  guide threads on OQ-1 and OQ-5, with questions for the Author.
  Outcome in version 0.4.0: only items 5 and 6 (OQ-5 and OQ-1) were taken
  up, differently from the proposal. "Schedule Authority" became "Guidance
  Source" (WD-20); what a Knowledge Base is, default selection, and
  Knowledge Base requirements became text and WD-21 to WD-23, resolving
  OQ-22; OQ-5 was narrowed and OQ-26 added; proposed OQ-26 to OQ-29 were not
  used. Terms, Request, and Response rows gained IDs for comments. The other
  items remain open for a later version.

- [2026-12-14-v0.5-review.md](2026-12-14-v0.5-review.md): the inputs to
  version 0.5.0, HLN Consulting's ICE working model and the open web guide
  threads on v0.4.0, and where each went.
- [2026-12-18-v0.6-review.md](2026-12-18-v0.6-review.md): the open web
  guide threads on version 0.5.0, the change each produced, and the
  disposition to post.

When a review input is resolved, note the outcome: accepted into `content/`,
recorded as a working decision, kept as an open question, or declined with a
reason.
