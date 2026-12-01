# Point & Ask

Point your camera at anything, ask a question, get a vision-model answer.
Built for [Pollinations quest #20023](https://github.com/pollinations/pollinations/issues/20023):
"an app that explains what the camera sees."

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## What it does

1. **📸 Snapshot** — rear camera frame captured locally as a JPEG data URI.
2. **❓ Ask anything** — free-text question or quick chips ("What era is this?", "Is this safe to touch?").
3. **🧠 Vision answer** — Pollinations vision model (`openai/gpt-5.4-nano`) reads the image and answers in one short paragraph.
4. **Graceful fallback** — if the vision API is busy, a text-only answer is served and clearly labelled; the app never breaks.

## Privacy posture

The snapshot stays a local data URI and is sent **only** inside the chat call the
user triggered. Nothing stored, nothing uploaded elsewhere. Aggregate only —
that's it.

## Files

| Path | What it is |
|---|---|
| `point.html` | Single-file app: camera → snapshot → vision chat → answer. |
| `SKILL.md` | Agent skill for the snapshot→vision-ask pipeline. |

## Billing

| Call | Cost |
|---|---|
| Vision question | ~0.004–0.01 Pollen |
| Typical session (10 questions) | ~0.07 Pollen |

Users sign in via `<polli-connect>` (Pollinations Pay) and spend their own Pollen;
a keyless fallback covers the first demo question.

## License

MIT.
