# SENTRI newsletter archive sync

The newsletter page reads `newsletter-data.json`; the page layout and archive records are separate. The daily **SENTRI & AI Monitor** automation has been updated to append new, verified entries to this file through the connected GitHub integration. It must read the latest file first, preserve existing records, avoid duplicate IDs, include source references, and commit only the JSON archive. Research entries include accessible explanations, technical context and a short visual sequence.

## Optional external monitor integration

For a future external monitor or other publishing service, this repository also accepts the `newsletter-entry` GitHub repository-dispatch event. Send an authenticated `POST` to `https://api.github.com/repos/Project-SENTRI/project-sentri.github.io/dispatches` with `Accept: application/vnd.github+json`, a token with repository Contents write permission, and this body shape:

```json
{
  "event_type": "newsletter-entry",
  "client_payload": {
    "entry": {
      "id": "unique-safe-slug",
      "type": "brief",
      "edition": "Edition title",
      "date": "2026-12-12",
      "title": "Article title",
      "dek": "One-sentence summary",
      "plain": "Accessible explanation",
      "technical": "Technical context and limitations",
      "visual": ["Step one", "Step two", "Step three"],
      "refs": [{"label": "Primary source", "url": "https://example.org/source"}]
    }
  }
}
```

The receiving workflow validates fields, requires HTTPS references, rejects duplicate IDs, and commits only the JSON archive. Never put a GitHub token in the public repository or in newsletter content; store it only in a trusted secret/credential store.
