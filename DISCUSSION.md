# Open Questions

Subjects to discuss. Nothing here is decided. See "Decided" in `README.md`; when a question is
decided, move it there with the date. Started 2026-10-31, last revised 2026-11-30.

"Leaning" is a starting position to challenge, not a decision.

## 1. Provider

Claude only for now (decided). Remaining:

1. Do the terms allow this use of the Claude API for the intended product?
2. When do other providers come in, and do they go behind the same Quill interface?

## 2. Interface

Event fields and the `format` compatibility rule were decided 2026-11-17 (see Output in
`README.md`); no heartbeat event 2026-11-18 (see Cleanup and stopping); the shell timeout
became the `--shell-timeout` flag 2026-11-20 (see Tools). A per-command timeout set by the
model, capped by the flag, could be added later.

## 3. Scope

1. What does the built-in system prompt say, beyond the safety rules and precedence order?
2. When does structured output come in? (A minimal MCP client was decided 2026-11-10, and
   a no-tools mode, `--tools none`, 2026-11-30; see Tools in `README.md`.)

## 4. Safety

The adversarial suite was decided 2026-11-21 (see "Adversarial suite" in `README.md`); its
live, non-blocking injection cases are not written yet.

1. What network access do tools get? Must package installs and test services be reachable?
2. How is the workspace boundary enforced in Quill and in the container?
3. Who performs independent security review?
4. What may be logged, and how long are logs retained?
5. Which actions need a hard block in every profile, for example pushing to Git?

## 5. To verify

Lookups, not discussions.

1. Pin the Anthropic Go SDK. Current docs use the `github.com/anthropics/anthropic-sdk-go/v2`
   module path; confirm on pkg.go.dev.
2. Does hitting a workspace spend limit return 402, or a 400 identified only by its message?
   If 400, map it to `billing`.
3. Check the prior-art table against official docs, especially Claude Code resume.
4. Check `quill` for name collisions; the repo went public on 2026-11-08.
5. Verified 2026-11-08 (live, Haiku 5.5): the API accepts consecutive user messages.
   `TestLiveResumeAfterInterrupted` cancelled a run mid-`shell`, resumed it, and completed.
6. Verified 2026-11-09 (live, one run): a high-effort `claude-opus-5-5` step that hit
   `max_tokens` 32,000 finished in about 5.3 minutes without streaming, about half the
   10-minute per-attempt timeout (about 100 output tokens per second across the run). The
   cut-off tool call was not run, and the model retried in smaller steps. Output speed
   varies with load, so streaming stays the fix if timeouts appear. The SDK estimates 15
   minutes for 32,000 tokens and refuses non-streaming requests over 10 minutes unless a
   request timeout is set, as Quill does.
7. Verified 2026-11-20 (live, one run each, Haiku 5.5, low effort): resuming works after
   a `refusal` and after an empty `end_turn`. Neither stop can be produced on demand, so
   `TestLiveResumeAfterRefusal` and `TestLiveResumeAfterEmptyEndTurn` answer one request
   with a synthetic reply through a local proxy and send every other request to the API.
   Quill saved neither turn. After a refusal of the first step, the resume sent two
   consecutive user text messages; after an empty `end_turn` that followed a tool call, it
   sent the tool result and then the prompt. The API accepted both and the tasks
   completed. A real refusal was not seen.
8. Verified 2026-11-08 (live): automatic prompt caching produces cache reads (about 9,800
   tokens read on the second step of `TestLiveCacheReads`).
9. Verified 2026-11-10 (live, one run, Haiku 5.5, high effort, trigger lowered to the
   50,000 minimum): `TestLiveCompaction` compacted twice in a 15-step run and completed.
   Threshold compaction worked on non-streaming requests with client tools, and the full
   history, thinking blocks after the compaction block included, was accepted on every
   later request without the thinking-binding beta. The compaction iteration reports its
   own cache reads and writes as well as input and output. Compaction is a beta API and
   this is one run on one model. The run used the API's default summary prompt.
   A second run the same day (one run, same settings, with Quill's own `instructions`)
   also completed in 15 steps with two compactions and a summary present. In every reply
   of that run each of the four top-level usage fields, cache fields included, equalled
   the sum of the `message` iterations, so adding the compaction iteration does not count
   anything twice. The docs state this only for input and output tokens.
10. Compaction, open and unverified:
    - Observation, cause unverified: the first summarising call read far less from the
      cache with Quill's instructions (about 2,500 tokens read, 55,600 written) than with
      the default prompt (about 47,300 read, 11,100 written). One run each.
    - Models or gateways without the beta are expected to fail with `bad_request`; not
      tried.
    - A compaction block with `content: null` (no summary, documented when tools are
      present) has not been seen live. Quill keeps and replays it; the docs say the API
      ignores it and nothing is compacted, so context keeps growing until a later
      compaction succeeds.
    - Verified 2026-11-20 (live, one run, Haiku 5.5, high effort, trigger 50,000):
      `TestLiveCompactionResumed` ran three tasks on one session file. The first stayed
      under the trigger. The second, a resume, compacted, and every later request started
      at the compaction message. The third resumed a session that already held a
      compaction: every request started at the saved summary, and the task completed with
      all 12 codes.
    - Since 2026-11-17 requests start at the latest compaction with a summary, so they no
      longer carry what compaction replaced; the session file still grows without bound in
      a long session. Verified 2026-11-17 (live, one run, Haiku 5.5, trigger 50,000):
      `TestLiveCompaction` compacted twice in 15 steps, every request after a summary
      started at the compaction message and was accepted, and the task completed. The
      first request after each compaction read nothing from the cache and wrote it anew;
      later requests read the growing trimmed prefix (about 14,000 to 37,000 tokens).
      Not compared against an untrimmed run, so whether trimming itself changes cache
      reads is not shown.
