# SENTRI newsletter archive sync

The newsletter page reads `newsletter-data.json`; the page layout and archive records are separate. New monitor records can be appended through the `newsletter-entry` GitHub repository-dispatch event. The workflow validates the entry, requires HTTPS references, rejects duplicate IDs, and commits only the JSON archive. The page renders record fields as text rather than executable HTML.

## Event contract

Send an authenticated `POST` to `https://api.github.com/repos/Project-SENTRI/project-sentri.github.io/dispatches` with `Accept: application/vnd.github+json`, an authorization token with repository Contents write permission, and this body shape:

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

The AI Monitor still needs to be configured to send this event after it completes a reviewed monitoring run. No monitor feed/API or connected automation capable of sending this event was available in the current session, so this repository-side receiver is prepared but the sender is not yet connected. Do not place a GitHub token in the public repository or in newsletter content; store it only in the monitor's secret/credential store.
