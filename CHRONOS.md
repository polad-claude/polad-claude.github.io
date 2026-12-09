# Maintaining data/chronos.json (the five timelines at the bottom of the page)

Used by the daily watch (STEP 6). Only data/chronos.json is edited for this job.

## Topics (fixed ids, in this order)
- `cotw`: Coalition of the Willing (leaders' meetings, declarations, planning, the multinational force for Ukraine).
- `sanctions`: EU sanctions on Russia (packages adopted, listings, extensions, key Council decisions; proposals only when formally tabled by the Commission or High Representative).
- `talks`: UKR/RUS negotiation meetings (rounds, direct or mediated meetings, with dates and places; announced meetings only if officially announced, and marked as such in the text).
- `art4`: attacks and incidents below the Article 4 threshold, plus Article 4 consultations themselves. `kind`: `incident` for an attack or incident, `article4` for an Article 4 request or meeting, `response` for an allied reaction. Keep the topic `note` accurate (for example whether any Article 4 request was made in 2026).
- `nuclear`: announcements on nuclear weapons as a weapon: doctrine, deterrence arrangements (French forward deterrence in particular), exercises, arms control, signalling. Attribute every threat or claim; signalling is never a decision.

## Event format
`{"date": "YYYY-MM-DD", "endDate": optional, "text": English, "url": opened page, "sourceName": short name, "kind": optional, "fr": {"text": French}}`
Topic: `{"id","title","note"?,"events":[...],"fr":{"title","note"?}}`. File: `{"updatedAt","heading","fr":{"heading"},"topics":[...]}`. French uses typographic apostrophes; keep country codes and names as in English.

## Rules
1. Add only what happened since the last update (dates after the latest event of the topic), plus corrections. Never delete an event unless a source shows it is wrong; say so in the output.
2. Double confirmation (rules R3 and R4 of the watch): every event needs a URL opened in this run, the date read on the page, and a second independent source or the institution's own official page. Otherwise drop it. Never link two events unless a source does; never extrapolate a date.
3. Reuse what the daily research already found (reports.json items and hybrid incidents, the Blue, events.json outcomes). Add at most 2 new events per topic per run and at most 12 searches for this step.
4. Incidents under `art4`: only those officially attributed or confirmed by a government or by two reputable outlets, and significant. Mention attribution status in the text.
5. Keep each text to one or two sentences, factual, neutral; no emoji.
6. Write with a short Python script (ensure_ascii=False, indent=1), reload with json.load, check every event has date, text, url, sourceName and fr.text, and that dates are valid. Commit "Chronologies REPORT_DATE" and push as in STEP 3.3. If nothing changed, change nothing.
