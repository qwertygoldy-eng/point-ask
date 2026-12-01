---
name: point-ask
description: Point your camera at anything, ask a question, get a vision-model answer. Use when the user wants to identify objects, plants, buildings, landmarks, or get context about what the camera sees.
---

# Point & Ask

Mobile-friendly camera app: snapshot what you see, type any question, get an
answer from a Pollinations **vision model**. Users spend their own balance via
`<polli-connect>`.

## Workflow

### 1. Snapshot

`getUserMedia({video:{facingMode:'environment'}})` → draw a frame to canvas →
`toDataURL('image/jpeg', 0.85)`. Photo stays in the page as a data URI.

### 2. Vision question

```
POST https://gen.pollinations.ai/v1/chat/completions
{"model":"openai/gpt-5.4-nano","max_tokens":180,"messages":[
  {"role":"user","content":[
    {"type":"text","text":"<QUESTION>"},
    {"type":"image_url","image_url":{"url":"data:image/jpeg;base64,..."}}]}]}
```

### 3. Graceful degradation

If the vision call fails (402/429/5xx), the app falls back to a text-only answer
**and labels it clearly** ("answered without image — vision API busy"). It never
shows a broken state.

## Safety / privacy

- Snapshot is a local data URI; it goes only to the Pollinations chat call the
  user triggers. No storage, no upload elsewhere.
- Keyless fallback lets first-time users try once.

## Billing

One vision question ≈ 0.004–0.01 Pollen depending on image size (JPEG 0.85
quality keeps it small). Billed to the signed-in user.

## Example

Point at a cathedral façade → "What era is this building?" → "Gothic revival,
late 19th century — note the pointed arches and rose window."
