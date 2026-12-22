# AgentTrace

**A coding agent says the tests pass. Which command ran, what failed first, and what changed in between?** AgentTrace turns the session log into a timeline you can inspect in your browser.

[Try the sample](https://yoloizaac.com/projects/agenttrace/#sample) · [Original log](examples/sample-session.jsonl) · [Sample report](https://yoloizaac.com/projects/agenttrace-report.md) · [Export format](src/export/markdown.ts)

[![AgentTrace with the synthetic sample loaded. The dashboard counts 28 events, ten tool calls and one failure.](docs/showcase/cover.png)](docs/showcase/overview.png)

## Trace a failed test in a minute

[Open the interactive example](https://yoloizaac.com/projects/agenttrace/#sample). It uses the output of the AgentTrace parser on the bundled synthetic log. You can inspect the sequence without installing anything or sharing your own data.

1. **Checks & error** shows four of the 28 events. Expand the first `npm test` to see the missing export.
2. Select **exportCsv**. Open the file edit at 09:00:58 to compare the old and new function names.
3. Return to **Checks & error**. Expand the second `npm test` to see three passing tests. The last command ran the build.

![AgentTrace filtering the bundled sample to three verification events and one error.](docs/showcase/timeline.png)

## What counts as evidence?

| Question | What the app can show |
| --- | --- |
| Did a tool report an error? | A linked result supplies the status. A missing result stays unknown. |
| Was the next command a retry? | A similar command after a failure is a candidate. AgentTrace labels the inference. |
| Was a test run? | A command name can suggest verification. Open its result to see what actually happened. |

The parser accepts Claude Code JSONL, JSON arrays, individual records and pasted text. Unrecognised input stays visible as an unknown event. The original log is still the source of truth.

## Bring a log from SessionPorter

[SessionPorter](https://github.com/yoloizaac/sessionporter) can export one selected session. Choose **Upload** and select `session.normalized.jsonl` from the reviewed bundle. Its sample is different from AgentTrace’s built-in example. The [synthetic handoff](docs/showcase/handoff.png) has **16 events, five tool calls, one failure and two verification events**.

## Privacy and limits

The browser parses the input locally. No account, API key or hosted model is required. A local viewer does not remove sensitive text from your input. Check exported reports and screenshots before sharing them.

The UI warns above 10 MB and rejects files above 25 MB. The timeline displays at most 1,500 matching cards at once. Narrow the filters for longer sessions.

## Run the full app locally

Use Node.js 22 and npm from the repository root. Start the dev server and open the URL printed by Vite. Select **Load sample** to see the full dashboard with 28 events, ten tool calls and one failure.

In **Timeline**, select **Verification** and **Error** together to reproduce the four rows above. Select **Reset**, then search for `exportCsv`. You can also import a log and download a Markdown report.

```
npm install      # install dependencies
npm run dev      # start the Vite dev server
npm run build    # type-check (tsc -b) and build for production
npm test         # run the Vitest suite (47 tests)
npm run lint     # run ESLint
```

The build type-checks the app and produces static files in `dist/`. The tests exercise the parser, the sample workflow and the Markdown export.

## Architecture

| Step | Implementation |
| --- | --- |
| Inspect the input and split it into records | [Detect format](src/parser/detectFormat.ts) · [Split records](src/parser/split.ts) |
| Map records to a common event model | [Normalize](src/parser/normalize.ts) · [Types](src/domain/event.ts) |
| Classify events and relate results to tool calls | [Classify](src/parser/classify.ts) · [Analyze](src/parser/analyze.ts) |
| Render the timeline and export a report | [Components](src/components/) · [Markdown](src/export/markdown.ts) |

[Architecture notes](planning/02-architecture.md) explain the data flow. The [privacy source check](src/__tests__/privacy.test.ts) and [runtime network test](src/__tests__/egress.test.tsx) cover the local processing boundary.

<details>
<summary>Assessment evidence, review notes and design decisions</summary>

## AI-agent development process

This repository was built for an AI-Native Builder assessment, using Claude Code
as the lead agent plus four purpose-built subagents, each of which left a
handoff note under [`planning/agent-handoffs/`](planning/agent-handoffs/):

- a scope reviewer challenged the feature list and flagged overbuild risk;
- a parser-design reviewer sampled the real Claude Code log schema (key names
  only, no content) and designed the tolerant pipeline and edge cases;
- a testing-and-security reviewer found a real stack-overflow bug in the content
  flattener and proposed the runtime egress trap;
- a UX-and-demo reviewer checked first-open clarity and accessibility.

What the AI got wrong and how it was corrected is documented honestly in
[`planning/07-problems-and-corrections.md`](planning/07-problems-and-corrections.md)
and [`planning/06-agent-contributions.md`](planning/06-agent-contributions.md).

## Testing

`npm test` runs 47 Vitest tests across parser correctness, every required
edge case (malformed JSONL, truncated line, JSON array, plain text, unknown
type, error event, tool call + result, empty, oversized, unsafe HTML, array
tool_result, MCP names, missing timestamps, duplicate ids, huge line, non-Claude
JSON), heuristic labelling, the Markdown export, safe rendering, and the two
privacy guards. The mapping from each planned case to a test is in
[`planning/05-test-plan.md`](planning/05-test-plan.md).

## Design decisions

- **Local parsing.** The browser can group events and count tool calls without sending the log to a model.
- **Visible uncertainty.** A command name can suggest a test or retry. The timeline labels those guesses `inferred` and keeps the original record available.
- **Partial input.** A malformed line becomes an unknown event. You can still inspect the rest of the session.
- **No saved history.** The app holds one session in memory. Save the Markdown report before reloading if you need a record.

See the [design notes](planning/04-decisions-and-tradeoffs.md) for the alternatives considered.

## Known limitations

- Retry detection is adjacency-based; it can miss non-adjacent corrections and
  over-match coincidental repeats. It is labelled inferred for this reason.
- The timeline renders up to 1500 cards, then shows a "showing N of M" notice;
  there is no virtualisation, so very large logs rely on filtering.
- Tool success / failure is only known when the log links a result to its call;
  otherwise it is shown as "unknown", not guessed.
- The visual design is deliberately plain (substance over skin for the time box).

## Future improvements

- Per-session diffing or comparison across two logs.
- Virtualised timeline for very large sessions.
- Richer linking of a tool call to the exact file region it changed.
- Optional, clearly-bounded retry correlation beyond simple adjacency.

## Assessment evidence map

| Requirement | Where |
| --- | --- |
| Planning notes | [`planning/00`](planning/00-assessment-interpretation.md) through [`planning/12`](planning/12-final-audit.md) |
| Agent handoffs | [`planning/agent-handoffs/`](planning/agent-handoffs/) |
| Normalized event model | [`src/domain/event.ts`](src/domain/event.ts) |
| Tolerant parser | [`src/parser/`](src/parser/) |
| Heuristics (labelled inferred) | [`src/parser/classify.ts`](src/parser/classify.ts), [`src/parser/analyze.ts`](src/parser/analyze.ts) |
| Markdown export | [`src/export/markdown.ts`](src/export/markdown.ts) |
| UI | [`src/App.tsx`](src/App.tsx), [`src/components/`](src/components/) |
| Tests (47) | [`src/__tests__/`](src/__tests__/) |
| Privacy guards | [`src/__tests__/privacy.test.ts`](src/__tests__/privacy.test.ts), [`src/__tests__/egress.test.tsx`](src/__tests__/egress.test.tsx) |
| Synthetic sample | [`examples/sample-session.jsonl`](examples/sample-session.jsonl) |
| Demo script | [`planning/09-demo-script.md`](planning/09-demo-script.md) |
| Agent-log export note | [`planning/agent-logs/`](planning/agent-logs/) |
| Final audit | [`planning/12-final-audit.md`](planning/12-final-audit.md) |

</details>

## License

MIT. See [`LICENSE`](LICENSE).
