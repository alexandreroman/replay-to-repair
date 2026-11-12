---
name: "Structured output with extended thinking needs Spring AI 2.0.2+"
description: "Spring AI 2.0.2+ puts the answer generation ahead of thinking blocks, so entity() parses the JSON; the LLM engine leaves thinking to the model default"
type: project
---

# Structured output with extended thinking needs Spring AI 2.0.2+

The LLM owner-selection engine sends no `thinking` field: Spring AI only adds
it when the options carry one (`AnthropicChatModel.createRequest`), so the
model's own default applies — adaptive thinking on `claude-sonnet-5`.

That is safe from Spring AI 2.0.2 on. There, `AnthropicChatModel#buildGenerations`
inserts the aggregate generation (accumulated text and tool calls) at index 0,
ahead of the generations it builds for `thinking` and `redacted_thinking`
blocks. `ChatResponse#getResult()` returns the first generation, and
`DefaultChatClient`'s content extraction — the text `entity(...)` hands to the
`BeanOutputConverter` — reads `getResult().getOutput().getText()`, so the
converter parses the JSON answer even when Claude deliberates.

Below 2.0.2 the aggregate generation is appended after the thinking ones, and
`entity(...)` parses the thinking text: an empty thinking text fails with
`MismatchedInputException: No content to map due to end-of-input`, a non-empty
one fails as malformed JSON, and a `redacted_thinking` block yields `null`.
The failure is intermittent and Temporal's Activity retry hides it — only the
extra attempt in the event history betrays it.

A thinking setting cannot live in `application.yaml`:
`spring.ai.anthropic.chat.thinking` is typed as the Anthropic SDK's
`ThinkingConfigParam`, which Boot's binder can neither instantiate nor convert
from a scalar; it takes an `AnthropicChatOptions` bean passed to
`ChatClient.Builder#defaultOptions`, which merges as a delta over the model's
options (`combineWith` concatenates list and map fields).

Thinking tokens count against the request's `max_tokens` (Spring AI default
4096) and add latency inside the 20s client timeout (see
[[client-timeouts-inside-activity-deadline]]).

**Why:** owner selection relies on `entity(...)` reading the answer; on an
older Spring AI the thinking block silently breaks it one call in twenty.

**How to apply:** keep `spring-ai.version` at 2.0.2 or later. An engine that
asks a chat model for structured output on an older Spring AI must disable
thinking or read the aggregate generation itself. See
[[spring-ai-structured-output]] and [[temporal-owns-every-retry]].
