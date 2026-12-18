# Meta AI API: the questions an agent builder asks

Answers the questions "is there an API for Meta AI answers with their sources". cloro's Meta AI endpoint is `POST https://api.cloro.dev/v1/monitor/meta-ai`.

Source: <https://cloro.com/docs/api-reference/endpoint/monitor-meta-ai>.

## Contents

- Which Meta AI
- Answers with citations
- Prompts that fail
- Countries
- Errors
- Cost

## Which Meta AI does cloro return?

cloro returns the answer from Meta AI at `meta.ai`, in a logged-out session. The result is what an anonymous visitor in the selected country sees. cloro does not return Meta AI inside WhatsApp, Instagram, Messenger or Facebook, and it cannot get content that needs a Meta login.

## Does cloro return Meta AI answers with their citations?

Yes. Send `prompt` and `country`. cloro runs the prompt through a proxy in that country and returns:

| Field | Content |
|---|---|
| `result.text` | The answer as plain text |
| `result.markdown` | The answer in Markdown, with headings, lists and tables. The citation chips are not in it. Needs `include.markdown: true` |
| `result.sources` | The web pages that Meta AI found: `position`, `label`, `url` |
| `result.citationPills` | One entry for each chip and source pair. Entries of one chip share a `citationPillId`. `position` points into `result.sources` |
| `result.html` | A URL of the page that Meta AI drew. Needs `include.html: true` |

Meta AI does not return shopping cards, ads or the queries behind the answer.

## Why did a prompt fail?

Logged out, Meta AI ends some prompts without an answer, for example some "best X" product prompts. Those requests fail. A failed request costs nothing. A retry of the same prompt does not help. Change the prompt.

## Where does it work?

All countries except `CN` and `RU`, where Meta's services are blocked. Where Meta AI is not offered, it answers that it is not available in the region, and the request fails. `state` targets a US state with `country: "US"`. Meta AI takes no `location`, `uule`, `hl` or `device`.

## Errors

| Error | Cause | Action |
|---|---|---|
| `400 VALIDATION_ERROR` | Prompt over 10,000 characters, or an unsupported country | Fix the request |
| `429 CONCURRENCY_LIMIT_EXCEEDED` | All plan slots are busy | Wait for a slot, or move the work to async |
| Request fails | Meta AI gave no answer, or is not offered in the country | Change the prompt or the country. Do not retry the same request |

## Cost

4 credits, sync or async. `state` adds +2.
