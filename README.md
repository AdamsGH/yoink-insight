# Yoink Insight

Insight adds AI summaries, prompts, model selection, and optional independent research to [Yoink](https://github.com/AdamsGH/yoink-core).

The active service runs in the shared Rust backend. This repository contains its frontend and retained legacy Python implementation, not a standalone native service.

## Use

```text
/about YOUTUBE_URL
/summary YOUTUBE_URL
/tldr URL
```

About and summary use transcripts. TLDR supports fetched content, saved prompts, aliases, domain bindings, language, and focus.

The Mini App provides user settings, aliases, provider controls, usage, and GitHub authorization. Current feature access and bans apply to every operation.

## Providers

The native service supports gateway/OpenRouter routes and supported personal provider settings. A user's own key remains separate from operator credentials.

Model catalogue data does not prove live model availability. Independent research requires actual citations. Streaming uses real provider deltas rather than simulated output.

## Configuration

Native configuration uses `YOINK_RUST_INSIGHT_*`, including `GATEWAY_BASE`, `GEMINI_KEY`, `MODEL`, and `AI_PROXY` suffixes.

AI transport requires an explicit SOCKS5 proxy. The native service does not read the old Python settings or promise a usable default completion model.

Provider credentials remain private. Do not copy them into examples, logs, or Git history.

## Documentation

- [Insight guide](https://github.com/AdamsGH/yoink-core/blob/master/docs/features/insight/README.md)
- [Runtime configuration](https://github.com/AdamsGH/yoink-core/blob/master/docs/features/insight/runtime.md)
- [Service contracts](https://github.com/AdamsGH/yoink-core/blob/master/docs/features/insight/contracts.md)
- [Installation](https://github.com/AdamsGH/yoink-core/blob/master/docs/operations/installation.md)
