# Build an asynchronous ACE Music cover workflow

<!-- adc-guide-date=2026-12-21 -->

Turn a city-pop demo you own into an acoustic folk arrangement. Keep the lyrics fixed so you can hear what the new instrumentation and vocal direction actually change. This developer guide adapts Ace Data Cloud's rainy-night cover workflow. It includes a local fixture, not a generated recording.

## 1. Find the reference track

You need Bash, `curl`, `jq`, an ACE Music–enabled API key in `ACEDATACLOUD_API_TOKEN`, and a completed platform track that your account can access and that you have permission to adapt. Keep your key out of Git. If all you have is a local recording, see the song integration guide below for reference import.

If you have the reference's original generation or import task ID, use the query in step 3 to retrieve it. Copy the chosen delivered track's `response.data[].id` into `REFERENCE_TRACK_ID`. The top-level `task_id` identifies a job; `audio_id` selects one particular track, not a filename or a URL.

## 2. Build the request and submit once

This block writes a payload locally without calling the API. Set `REFERENCE_TRACK_ID` to your chosen track ID and replace the sample lyrics with the full lyrics from that reference before submitting.

```bash
jq -n --arg track "${REFERENCE_TRACK_ID:-YOUR_TRACK_ID}" '{
  action:"cover", model:"acemusic-v1.1", audio_id:$track,
  lyric:"[Verse]\nRain draws lines across the glass\nThe last bus turns the corner\n[Chorus]\nStay until the streetlights fade\nWe can take the long way home",
  style:"Fingerpicked acoustic guitar, light percussion, restrained vocals; open up in the chorus",
  audio_influence:60, async:true
}' > cover.json
jq '{action, model, audio_id, audio_influence}' cover.json
```

`lyric` and `style` are required; `title` is optional. Leave out `custom` and `prompt`. `audio_influence` ranges from 1 to 100 (default 60). It adjusts the influence of the audio reference, not a percentage of fidelity. Describe the vocal delivery you want rather than naming a singer to imitate.

**Live submission can incur a charge.** Set `COVER_REQUEST_KEY` to a unique value for this intended cover and save it alongside the exact payload before sending.

```bash
jq -e '.audio_id != "YOUR_TRACK_ID" and (.audio_id | length > 0)' cover.json >/dev/null &&
curl -sS --fail-with-body --max-time 30 'https://api.acedata.cloud/acemusic/audios' \
  -H "Authorization: Bearer ${ACEDATACLOUD_API_TOKEN:?Set your API key}" \
  -H "Idempotency-Key: ${COVER_REQUEST_KEY:?Set a request key}" \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @cover.json > submission.json && jq -er '.task_id' submission.json
```

An accepted asynchronous request returns HTTP `202` with a `task_id`, usually `status: created`, and a `trace_id`. Save the response; acceptance does not mean audio is ready.

## 3. Retrieve the existing task and inspect delivery

Set `TASK_ID` to the saved cover task ID (or the reference's task ID when looking up a track). This query does not create another cover.

```bash
jq -nc --arg id "${TASK_ID:?Set your saved task ID}" '{action:"retrieve",id:$id}' |
  curl -sS --fail-with-body --max-time 30 'https://api.acedata.cloud/acemusic/tasks' \
    -H "Authorization: Bearer ${ACEDATACLOUD_API_TOKEN:?Set your API key}" \
    -H 'Content-Type: application/json' -H 'Accept: application/json' \
    --data-binary @- > task.json
```

To try result handling without a key or network, save this **synthetic fixture** as `task.json` instead:

```json
{"state":"partial_failed","response":{"data":[{"id":"demo-a","state":"succeeded","audio_url":"https://example.invalid/cover-a.mp3"},{"id":"demo-b","state":"failed"}]}}
```

```bash
jq '{state:(.state // .status), playable:[.response.data[]? |
  select(.state == "succeeded" and ((.audio_url // "") | length > 0)) |
  {id, audio_url}], error:.response.error}' task.json
```

The fixture should report `partial_failed` with just `demo-a` in `playable`; its URL is not playable. A fully successful live cover returns two candidates. Stop polling on `succeeded`, `partial_failed`, or `failed`; keep usable tracks from a partial result and inspect the error. For a nonterminal state, query the same task again after a few seconds; back off and cap the total wait, then save the ID so the user can resume later.

## Common failures

| Symptom | What to do |
| --- | --- |
| Cover rejects the reference | Check access and use a delivered track's `id`, not a task ID or URL. Confirm model, lyrics, and style. |
| `401` or `403` | Check the key and the application's endpoint permissions. Never log the authorization header. |
| Task query returns `404` | Check that the query uses a task ID and a key with access to the original job. |
| `429` or a transient query failure | Back off and query the same ID. Don't fire another creation request. |
| Submission times out or reports `submission_unknown` | Preserve the key, payload and any task or trace IDs. Check the original task if you have its ID. If retrying the same submission is necessary, keep the same key and payload. |
| HTTP `200` but no playable track | `200` only confirms the query. Inspect task and track states and check for `audio_url`; a missing cover image is not an audio failure. |

When audio is ready, listen at similar volume. Check whether the lyrics remain intelligible, whether the chorus opens where you asked it to, and whether the acoustic arrangement keeps the mood you liked in the reference. Listen to both candidates before selecting one. Confirm publication and commercial rights separately if you plan to share the result.

## Sources

- [Ace Data Cloud: A song reimagined with ACE Music](https://platform.acedata.cloud/blog/acemusic-cover-song-reimagined-rainy-night?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusic_cover_readme_source_blog)
- [ACE Music song and reference audio integration guide](https://platform.acedata.cloud/documents/acemusic-audios-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusic_cover_readme_docs)
- [ACE Music task query integration guide](https://platform.acedata.cloud/documents/acemusic-tasks-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=acemusic_cover_readme_docs)
