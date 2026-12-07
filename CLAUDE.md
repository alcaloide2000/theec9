# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run main app
streamlit run app.py

# Run standalone class app
streamlit run class_test.py

# Run on a specific port
streamlit run app.py --server.port=8501
```

## Repository structure

| File | Purpose |
|---|---|
| `app.py` | Main Streamlit app — 7 tabs, auth gate, Excel-backed practice modules |
| `class_test.py` | Standalone Streamlit app — Class tab only, no auth, reads from `class_cache.json` |
| `class_cache.json` | All class content: sections (markdown) + multiple-choice tests, one entry per class |
| `wall_phrasal_verbs.json` | Hand-curated particle → concept → verb data for the 🧱 Wall of Phrasal Verbs sub-tab in `class_test.py` |
| `brain_buffet_topics.json` | Hand-curated topic → situation cards for the 💡 Giovanna's topics sub-tab of Brain Buffet in `class_test.py` |
| `the.xlsx` | Multi-sheet Excel workbook — source data for all practice modules |
| `Procfile` | Render start command for `app.py` |
| `requirements.txt` | `streamlit`, `pandas`, `gTTS`, `openpyxl` |
| `assets/profilepictures/` | Circular avatar images shown in tab labels (`kyle.jpg`, `julia.jpg`, `juls.jpg`, `brain_buffet.png`) |
| `assets/EC logo in blue with white.png`, `assets/eclogo.png` | The English Collective logos used by `class_test.py` (see "Brand theme") |
| `mindmap_kyle.html` | Interactive markmap mind map of all Kyle class content — searchable, expandable |
| `mindmap_kyle_network.html` | Alternative vis-network graph view of Kyle class content (not maintained since Jun 2026; new classes only go into `mindmap_kyle.html`) |
| `static/mindmap_kyle.html` | Copy of `mindmap_kyle.html` served at `/app/static/mindmap_kyle.html` via Streamlit static serving |
| `static/manifest.json`, `static/icon-192.png`, `static/icon-512.png` | Web app manifest + icons that make `class_test.py` installable on Android (Chrome → "Install app"). A `st.html` script right after `st.set_page_config` in `class_test.py` adds the `<link rel="manifest">` and `theme-color` tags to the page head |
| `.streamlit/config.toml` | Enables `enableStaticServing = true` so files in `static/` are publicly accessible |

## app.py architecture

Single-file Streamlit app backed by `the.xlsx`.

**Data flow:** Excel sheets loaded once at startup via `@st.cache_data`. Each tab filters its DataFrame and picks random rows on button clicks.

**State:** All inter-widget state lives in `st.session_state`. Each module uses prefixed keys (e.g. `warm_*`, `rep_*`, `pic_*`). Filter/dropdown changes reset that module's keys so count and score start fresh.

**Modules and their Excel sheets:**

| Tab | Sheet | Key columns |
|---|---|---|
| Warm-Up | `warm` | `structure`, `esp`, `eng` |
| Reported Speech | `reportedsp` | `story`, `direct`, `reported` |
| Interrogative | `question` | `word`, `answer`, `question` |
| Pictures | `pictures` | `name` (filename in `/assets/`), `eng` |
| Question Tags | `tags` | `sentence`, `tag` |
| Never Done | `never` | `question`, `answer` |
| Class | — | reads from `class_cache.json` via `_load_class_cache()` |

**Audio:** `generate_audio(text)` calls gTTS and returns raw MP3 bytes, played via `st.audio()`. Canadian accent (`lang='en', tld='ca'`).

**Auth:** Login/register gate backed by `users.json` (gitignored). Progress persisted to `progress.json` and `history.json` (both gitignored).

**Warm-Up extras:** below the practice controls the Warm-Up tab has two expanders. "Edit questions" is an `st.data_editor` over the `warm` sheet (`structure`, `esp`, `eng`); "Save changes" writes that sheet back into `the.xlsx` with `pd.ExcelWriter(mode='a', if_sheet_exists='replace')` and clears the `load_data` cache. "My test history" shows the logged-in user's completed rounds from `history.json`, newest first, with a % column.

## class_test.py architecture

Lightweight standalone app — no auth, no Excel, no other tabs. Reads entirely from `class_cache.json`.

**Page title:** "The gym" — set in both `st.set_page_config` and `st.title()`.

**Brand theme:** styled after `theenglishcollective.com` (navy `#002462`, blue `#385DFF` / hover `#1E42DD`, red `#E80000`, Poppins) by `_BRAND_CSS` at the top of `class_test.py`. It is CSS, not a `[theme]` block, because `.streamlit/config.toml` is shared with `app.py`, which keeps its own look. Three details to keep:
- `@import` must stay the first rule in `_BRAND_CSS`, or the font silently doesn't load.
- Colours that differ between light and dark mode use `light-dark()` in the `--ec-*` variables on `.stApp`, where Streamlit sets `color-scheme`. Don't use `st.context.theme.type` for this: it reported "light" on a dark-theme server (Streamlit documents it as unreliable on a session's first run).
- Selectors use `data-testid`, so re-check them when bumping Streamlit. To find anything left in Streamlit's default red, scan the page for computed colours equal to `rgb(255, 75, 75)`.

Logos: `assets/EC logo in blue with white.png` goes in the navy top bar via `st.logo`. `assets/eclogo.png` goes in the page footer (on a white chip, since its black lettering vanishes in dark mode) and its left part is cropped for the favicon. The script opens `eclogo.png` at startup, so both files must be committed. The sync player's iframe loads Poppins separately.

**Previous look:** the Git tag `pre-brand-theme` (on GitHub, pointing to `633a4e2`) is the whole app as it was before this theme, kept at the user's request. Don't delete or move it. The theme itself is commit `a671993`. To see the old version, use `git show pre-brand-theme:class_test.py` or a `git worktree`; to take the theme off the live site, `git revert a671993` and push (with the user's OK).

**Media comes from a CDN on Render (bandwidth):** every mp3/image the page shows goes through `_media_src(path, mime)`. On Render (where `RENDER_GIT_COMMIT` is set) it returns a jsDelivr URL pinned to the deployed commit (`cdn.jsdelivr.net/gh/alcaloide2000/theec9@<sha>/...`, which works because the repo is public); locally it returns a base64 `data:` URI so the app still works offline. Never base64-embed media directly again: Streamlit re-sends every element (all tabs and closed expanders included) on each rerun, so embedding re-sent ~35 MB per click and used up Render's 5 GB free bandwidth in Dec 2026 (services suspended). With the CDN a rerun is ~0.3 MB. A file must be committed and pushed to be served, which a Render deploy already implies.

**JSON loading is cached:** `_load_class_cache()` and `_load_phrasal_wall()` go through `_read_json_cached(path, mtime)`, an `st.cache_data` function keyed on the file's modification time, so each file is parsed once per server process and an edit or `git pull` is picked up without restarting. Don't rename `mtime` with a leading underscore: `st.cache_data` leaves `_`-prefixed parameters out of the cache key, so stale content would be served. Nothing mutates the returned data (every list built from it is new); keep it that way.

**Five outer tabs:** `st.tabs(["English with Kyle", "Essential English · Julia", "English Time with Juls", "Natural English", "Brain Buffet"])`. Classes are split by the `teacher` field (`"kyle"` / `"julia"` / `"juls"` / `"natural"` / `"brain_buffet"`). Each tab has its own session state key (`sel_kyle` / `sel_julia` / `sel_juls` / `sel_natural` / `sel_brain_buffet`) for the selected class index.

**Brain Buffet sub-tabs:** `st.tabs(["Classes", "💡 Giovanna's topics"])`. Classes is the usual `_render_teacher_tab`. Giovanna's topics is `_render_bb_topics(_load_bb_topics())`, which reads `brain_buffet_topics.json` (a separate file, like the phrasal wall, loaded through `_read_json_cached`). It's a list with one topic per class: `cls`, `date`, `topic`, `icon` (emoji), `context`, and `situations` (`icon`, `title`, `context`, `phrases: [{"en", "es"}]`). A selectbox (`bb_topic`) picks one topic, newest first and selected by default, or "📚 All topics" (the last option). The chosen topics render as one `st.html` block: a navy header per topic, then a grid of situation cards. The header names the class date in plain text, not as a `?class=` link, because the deep link only handles Kyle classes. It's curated by hand. So far it covers Dec 3, Nov 26, Nov 19, Nov 12, Nov 5 and Oct 29, working back from the newest class; the user adds more classes on request, so don't add a topic for every new Brain Buffet class unless asked. Keep the header's topic name in a `div`, not an `h3`: the brand CSS colours headings navy, which hides them on the navy header.

**Kyle sub-tabs:** The English with Kyle tab contains seven nested sub-tabs: `st.tabs(["Classes", "🧠 Mind Map", "🦜 Warm-Up Lingo", "📘 Agility Accelerator", "❓ The Interrogative Challenge", "📰 Reported Speech", "🧱 Wall of Phrasal Verbs"])`. The Reported Speech sub-tab is described under "Reported Speech" below. The Classes sub-tab renders the class selector and content. The Mind Map sub-tab shows a full-width `st.link_button` that opens `/app/static/mindmap_kyle.html` in a new browser tab. The Warm-Up Lingo sub-tab runs a Duolingo-style quiz (see below). The Agility Accelerator sub-tab renders the standalone `kyle_agility_accelerator` entry (see below). The Interrogative Challenge sub-tab renders statement/question pairs collected from all dated Kyle classes, grouped by class then section, each with click-to-hear synced audio (see below).

**Warm-Up Lingo:** `_collect_warmup_questions(kyle_classes)` scans all Kyle classes and collects every question from tests whose title contains `"warm"` (case-insensitive). `_render_warmup_linguo(all_qs)` drives the quiz — screens controlled by `linguo_started` / `linguo_idx` / `linguo_batch` in `st.session_state`. Inner helper `_start_round(batch)` sets up a new round: `batch="all"` shuffles the full pool; `batch=10` draws `random.sample(all_qs, 10)`.
- **Start screen** — question count, horizontal radio ("All questions (N)" / "10 random questions"), Start button. Stores chosen batch in `linguo_batch` and calls `_start_round` on click.
- **Question screen** — progress bar, `linguo_idx`/total counter, live score, question text, option buttons. Clicking an option sets `linguo_selected` and `linguo_answered`; increments `linguo_score` if correct; reruns.
- **After answer** — options replaced by colour-coded HTML divs (`_linguo_option_html`): green = correct, red = wrong selection, grey = unchosen. Feedback message + class source caption + "Continue →" button that increments `linguo_idx` and clears `linguo_answered`/`linguo_selected`.
- **Finish screen** — score, percentage, motivational message, "Play Again" (calls `_start_round(linguo_batch)` — redraws a fresh set of the same size without returning to the start screen) / "Quit" (resets `linguo_started`).

New warm-up questions are picked up automatically — no code change needed, only adding the test to `class_cache.json`.

**The Interrogative Challenge:** `_collect_interrogative_pairs(kyle_classes)` scans every dated Kyle class's section `content` markdown for two-column tables headed `| Statement | Question |` or `| Answer | Question |` (case-insensitive), extracts every data row as a `{left_label, left, question, from_date, from_topic, from_section}` pair, and separately returns a `section_audio` dict keyed by `(date, topic, section_title)` of any section that carries pre-generated `interrogative_audio` / `interrogative_timings` fields (see below). `_render_interrogative_challenge(pairs, section_audio)` groups the pairs by class (newest first) then by section, same as before. Only sections that actually use the pipe-table format are picked up; free-text bullet/blockquote drills (e.g. `"6. Interrogative Challenge: Which vs. Where & Whose"`, which uses `- *statement* → **question**` prose instead of a table) are intentionally skipped rather than parsed with a fragile regex.
- **With pre-generated audio** (the common case — every section as of this writing has it): the group's pairs are flattened into an alternating Statement/Question (or Answer/Question) item list and rendered through the same `_render_agility_section_synced(sec)` karaoke-sync player used by the Agility Accelerator's "Mastering the Interrogative" sections — click play, current sentence highlights as it plays.
- **Without audio** (fallback for a section whose table was just added to `class_cache.json` and hasn't been regenerated yet): renders as a plain markdown table, same as the original static behavior.

Unlike Warm-Up Lingo, new tables are **not** picked up with synced audio automatically — the table renders as a plain fallback table until its class's section gets `interrogative_audio` / `interrogative_timings` fields via the regeneration step below.

**Reported Speech:** `_collect_reported_speech(kyle_classes)` scans every dated Kyle class's section `content` for two-column tables headed `| Direct speech | Reported speech |` (case-insensitive). Rows whose direct cell starts with a bold speaker tag (`**Name:** "..."`) become dialogue lines, grouped under the nearest preceding markdown heading (e.g. `### Conversation 1 — Philip & Nigel`), or the section title if there's no heading. All other rows (tense backshift, time & place words) become grammar-rule rows. The collector returns `(lines, rules, dialogue_audio, class_audio, all_audio)`, where `dialogue_audio` holds each section's `reported_audio` entries (see "Reported Speech audio" below). `_render_reported_speech(lines, rules, dialogue_audio, class_audio, all_audio)` shows the rules (deduplicated) in a "📏 The rules" expander, then the all-classes track (see below), then one expander per class (newest first) with its dialogues. A "Practice mode" toggle (on by default, key `reported_practice`) renders each line as the direct speech with a collapsed HTML `<details>` "Show reported speech" reveal; switching it off shows the plain two-column table. New content is picked up automatically, with no code change needed: give each dialogue line the `**Speaker:**` prefix and each dialogue its own `###` heading.

**Wall of Phrasal Verbs:** `_render_phrasal_wall(_load_phrasal_wall())` renders `wall_phrasal_verbs.json` (a separate file, not `class_cache.json`, so it never shows up in the class selector). It follows Kyle's "particle + concept" method: a list of particles (`in`, `into`, `out`, `up`, `back`, `off`, `down`), each with `concepts` (`concept`, `es` Spanish meaning, `icon` emoji, optional `note` raw HTML) and their `verbs` (`verb`, `meaning`, `example`, optional `cls` class id for a "→ Go to class" link). It is rendered as one `st.html` block of coloured "bricks", one per concept, where each verb is a `<details>` reveal. A particle radio (`wall_particle`) and a verb search box (`wall_search`) filter it. Particle colours are in `_WALL_COLORS` (`up` = green, added for the Oct 6 *start up* / *end up*; `back` = red and `off` = slate grey, added for the Oct 13 *pay back* / *pay off*; `down` = dark gold, added for the Oct 27 *look down on*; `apart` = magenta, added for the Nov 10 *tell apart*; `for` = dark cyan, added for the Nov 24 *stand for*), and a new particle falls back to teal. The particle radio is built from the JSON, so a new particle needs no other code change. `wall_phrasal_verbs.json` is a plain `json.dumps(..., ensure_ascii=False, indent=2)` with no trailing newline, so load → edit → dump round-trips without unrelated diffs. It is curated by hand, and every new Kyle class with phrasal verb content must be added to it (see "After adding a Kyle class").

**Reported Speech audio:** a section can carry `reported_audio: [{"dialogue", "audio", "timings"}]`, one entry per dialogue in that section. `dialogue` must match the dialogue's group name exactly (its `###` heading, or the section title if there's none). When a dialogue has an entry whose `timings` length is exactly 2 × its line count, it renders through `_render_agility_section_synced(..., title=..., blur_labels={"Reported speech"})`. Each line becomes two items: direct speech (`secondary` = the speaker) and then the reported version (`secondary: "Reported speech"`). In practice mode the reported items are CSS-blurred until they start playing or are clicked. `blur_labels` is an optional parameter of the shared player, so the other callers are unaffected. Dialogues without matching audio fall back to the `<details>` reveal or the plain table. A new dialogue added to `class_cache.json` has no audio until it's generated.

**Whole-class Reported Speech audio:** a section can also carry `reported_audio_full: {"audio", "timings"}`, which is one mp3 covering every dialogue line of the class in document order (2 timings per line). The collector returns it as a fourth value, `class_audio`, keyed by class date. When its `timings` length is exactly 2 × the class's total line count, the class expander shows a radio (`reported_mode_<date>`, "Whole class (one track)" / "By conversation"), and the whole-class option renders a single synced player with one named group per dialogue. Generate it with the same voices, rate and pauses as the per-dialogue files, plus a **4000ms** gap after the last line of each dialogue except the final one. Save it as `assets/classes/english_with_kyle/Reported_speech/YYYY-MM-DD Whole class.mp3`. So far only `kyle_20260924` has one. If any of the class's dialogue tables change, regenerate this file too.

**All-classes Reported Speech audio:** the top of the 📰 Reported Speech sub-tab (under the Practice-mode toggle, above the class expanders) shows one synced player covering **every** dialogue line of **every** Kyle class, oldest class first and in document order within each class, with one named group per dialogue (`YYYY-MM-DD · <dialogue>`). It is stored as `reported_audio_all: {"audio", "timings", "dates"}` on the newest class's reported-speech section (currently `kyle_20260929`'s "3. Reported Speech: Luigi & Anna (Dictation)"). The collector returns it as a fifth value. It only renders while `dates` equals the set of class dates that have dialogue lines **and** `timings` length is exactly 2 × the total line count, so adding a class with a new dialogue hides it until it's regenerated. Use the same voices, rate and pauses as the whole-class file (4000ms after the last line of each dialogue except the final one), save it as `assets/classes/english_with_kyle/Reported_speech/All classes.mp3`, and move the `reported_audio_all` field onto the new class's section when you regenerate it.

**Generating Reported Speech audio:** use the same offline edge-tts → PCM (slice to `frame.samples`) → single `lameenc` pass pipeline as the Agility Accelerator (48 kbps, 24 kHz mono, rate `-5%`).
- **Voices:** direct speech uses a per-speaker voice so dialogues sound like two people. The mapping so far: Philip & François `en-US-GuyNeural`, Nigel & Luigi `en-GB-RyanNeural`, Inês `en-GB-SoniaNeural`, Anna `en-CA-ClaraNeural`. The reported version is always `en-CA-LiamNeural` (Kyle's voice). Add new speakers to the mapping, and make sure the two people in one dialogue get different voices.
- **Spoken text:** strip the `**` markers, the surrounding quotes and any `(parenthetical alternative)` from the cell text.
- **Pauses:** **5000ms** after each direct line (time to report it yourself), **2500ms** after each reported line.
- **Files:** save under `assets/classes/english_with_kyle/Reported_speech/` as `YYYY-MM-DD <dialogue>.mp3`, with filenames ASCII-only (`&` → `and`, accents stripped, `—` removed).
- **Writing back:** only append/patch the entries that aren't in HEAD's `class_cache.json`, so the rest of the file keeps its formatting.
- **Changes:** if a dialogue's table changes, regenerate its mp3 and `timings` together.

**Generating Interrogative Challenge section audio + timings:** Same offline pipeline as the Agility Accelerator's "Mastering the Interrogative" sections (edge-tts, `en-CA-LiamNeural`, rate `-5%`, PCM decode-concat-reencode via PyAV + `lameenc`; see that section's rationale for why raw mp3-byte splicing is avoided). Per dated class, per section that contains a `| Statement/Answer | Question |` table: flatten every row into two items — `{text: left, secondary: left_label}` then `{text: question, secondary: "Question"}` — in table order (a section with more than one such table in its `content`, e.g. an Answer block followed by a Statement block, gets one merged audio file covering all its tables in document order). Gap rule (identical to the Agility Accelerator's Section 6 exception): **5000ms** after a Statement/Answer item (thinking time before the question plays), **2500ms** after a Question item. No comma-splitting (none of the source pairs contain commas — re-check before reusing this rule if new content does). Save the mp3 under `assets/classes/english_with_kyle/Interrogative_challenge/` named after the section's exact title (same sanitization as Agility Accelerator: `\/:*?"<>|` stripped, `:` → ` -`). Write the resulting `audio` relative path and `timings` list directly onto that section's object in `class_cache.json` as `interrogative_audio` / `interrogative_timings` — sibling fields to the existing `content`, not a replacement for it (the same section's markdown table still renders normally in the Classes sub-tab via `_render_class`, and doubles as the fallback if audio generation is skipped). If a table's content changes, regenerate that section's audio and `timings` together — they're positionally indexed with no id to re-match against.

**Agility Accelerator:** A standalone practice resource (not a dated class) stored as a single special entry in `class_cache.json` with `id: "kyle_agility_accelerator"`. It's excluded from the date-based class selector, the Warm-Up Lingo question pool, The Interrogative Challenge and Reported Speech because its `teacher` is `"kyle_resource"`, not `"kyle"`: all of those are fed from `kyle_classes`, which is built with `c.get("teacher", "kyle") == "kyle"`. The entry itself is looked up by `id`. Keep that teacher value — changing it to `"kyle"` would put the entry in the class selector. Rendered by `_render_agility_accelerator(cls, header)` and `_render_agility_item(item)`, which use a different section schema than regular classes:
- `sections[].intro` — optional markdown shown at the top of the section's expander.
- `sections[].audio` — path (e.g. `"assets/classes/english_with_kyle/Agility_accelarator/3. Common Collocations.mp3"`) to a single pre-generated mp3 covering every sentence in that section. Not gitignored — must be committed like images.
- `sections[].timings` — list of `[start, end]` second offsets (floats, one pair per item in flattened group→item order) into `sections[].audio`. Every section has this. `_render_agility_accelerator` calls `_render_agility_section_synced(sec)`, which base64-embeds the mp3 into a `components.html` block alongside all the section's sentences, and JS on the `<audio>` element's `timeupdate` event highlights (`.active` class) whichever `.sentence` div's `[start, end)` range contains the current playback time — karaoke-style sync. `items[].text` markdown (only `**bold**` is used anywhere in the data) is converted to `<strong>` with a regex since this path renders raw HTML, not `st.markdown`.
- `sections[].groups[]` — each has an optional `name` (rendered as a bold subheading) and a list of `items`.
- `items[].text` — markdown shown to the user (e.g. `"**Be** — I was happy, but I wasn't satisfied."`); only `**bold**` spans are supported.
- `items[].secondary` — optional Spanish translation/note, shown as a smaller grey line above `text`. May contain raw HTML (e.g. `<b>`/`<i>`) — rendered unescaped.
- `items[].speak` — plain-text version of the sentence (no markdown/bold). Only used offline when generating the section's audio file and its `timings` — **not** used at runtime for TTS; there is no per-sentence TTS or listen button in the app (removed 2026-08).
- `_render_agility_item(item)` (legacy path, kept for any future section added without `timings`) renders `secondary` + `text` + a slim custom `<hr>` as a **single** `st.markdown(..., unsafe_allow_html=True)` call to keep line spacing tight.

**Generating Agility Accelerator section audio + timings:** There is no live TTS in the app for this feature — each section's `audio` mp3 and `timings` array are pre-generated offline and committed together. gTTS (used elsewhere in the app) sounds robotic and low-quality (64kbps/24kHz) for this use case, so use **edge-tts** (Microsoft's free neural TTS, no API key) with the `en-CA-LiamNeural` voice (Canadian male, matches Kyle's own accent) instead. Neither `edge-tts`, `lameenc`, `mutagen`, nor `av` (PyAV) are in `requirements.txt` — they're only needed for this offline generation step, not at runtime, so `pip install edge-tts lameenc mutagen av` ad hoc (requires `dangerouslyDisableSandbox: true` on Bash for the network calls). If edge-tts fails with `WSServerHandshakeError: 403` from `speech.platform.bing.com`, the installed version is outdated (Microsoft rotates the client token); `pip install -U edge-tts` fixes it (7.3.1 worked on Oct 13, 2026). The script can end with `Segmentation fault` (exit code 139) when the interpreter shuts down after using PyAV; if it printed its final line, the mp3 and timings were already written, so check the file's duration rather than rerunning. Write a one-off script (in the scratchpad dir) that, per section, per item (in flattened group→item order):
1. If `items[].speak` contains a comma **and** the section uses comma-split pauses (see the per-section table below — not all do), split on the **first** comma into two clauses, synthesize each separately via `edge_tts.Communicate(text, "en-CA-LiamNeural", rate="-5%").stream()`, decode each clip to PCM with PyAV (`av.open` + `av.AudioResampler(format="s16", layout="mono", rate=24000)`), and join the two PCM arrays with a block of zero-samples sized to that section's comma-gap duration. If there's no comma, or the section doesn't use comma-splitting, decode the whole synthesized sentence to PCM as one clip.
2. Track a running sample-count cursor (at 24000 Hz) and record `[cursor/24000, (cursor+len(item_pcm))/24000]` as that item's timing entry; advance the cursor by `len(item_pcm) + len(gap_pcm)` where the gap length is that section's between-item gap (see table below; section 6 additionally depends on the item's `secondary` field).
3. Append every item's PCM + trailing gap PCM into one big in-memory array for the whole section, then encode it **once** with `lameenc` (`set_bit_rate(48)`, `set_in_sample_rate(24000)`, mono) into a single mp3, saved under `assets/classes/english_with_kyle/Agility_accelarator/` (note: folder name is spelled without the second "e" — `Agility_accelarator`, not `Agility_accelerator`) using the section's exact title as the filename (sanitizing `\/:*?"<>|` if present, `:` → ` -`), then set that section's `audio` field to the relative path and its `timings` field to the recorded list.

**Why decode-concat-reencode instead of splicing raw mp3 bytes:** an earlier version of this script synthesized each clause/gap as its own independently-LAME-encoded mp3 and concatenated the raw bytes. That mostly plays back fine, but every independent encode carries its own small encoder priming/padding overhead, and those overheads compound across the ~2-3 splices per item — on a 64-item, ~465s section this produced roughly 5s (~1%) of drift between the computed `timings` and the actual decoded playback length, enough to visibly desync the karaoke highlight by the end of the section. Decoding every clip to raw PCM up front, concatenating the *samples*, and running a single `lameenc` pass over the whole section eliminates the internal splice points entirely, so the file's real duration matches the arithmetic `timings` to within a few tens of milliseconds. Always use the PCM pipeline, not raw byte concatenation, when (re)generating a section's audio.

**PyAV plane-buffer gotcha (must slice to `frame.samples`):** when pulling PCM out of `resampler.resample(frame)`, do **not** append `bytes(rframe.planes[0])` directly — the plane's `buffer_size` is padded/aligned and can be noticeably larger than the frame's actual valid data (observed: 1216-byte buffer for a 576-sample s16 mono frame, i.e. 1152 valid bytes — 64 bytes of leftover/uninitialized buffer content per frame). Appending the raw plane pulls that padding in as audio *in the middle of* the concatenated stream (not just at the end), which decodes as a faint periodic buzz/static across the entire clip — easy to miss on a quick listen but audible as "poor quality/noise" on a full playthrough. Always slice explicitly: `bytes(rframe.planes[0])[:rframe.samples * bytes_per_sample]` (2 bytes/sample for s16), for every frame from both the main `resampler.resample(frame)` loop and the final `resampler.resample(None)` flush call. If a section's audio ever sounds noisy/staticky, this is the first thing to check before re-suspecting the TTS voice or encoder settings.

**Per-section comma-split pause / between-item gap values** (not a single global default — check this table before regenerating a section):

| Section | Comma-split pause | Between-item gap |
|---|---|---|
| 1. Common Irregular Verb Practice | 450ms | 500ms |
| 2. Irregular Verbs: Simple Past vs. Present Perfect | 900ms | 900ms |
| 3. Common Collocations | 900ms | 900ms |
| 4. Comparatives and Superlatives | none (see exception) | 2500ms |
| 5. Such + Irregular Verbs | 450ms | 500ms |
| 6. Mastering the Interrogative | none (no commas in content) | see exception |
| 7. Focused Pronoun Practice | 450ms | 900ms |

**Section 4 exception:** `"4. Comparatives and Superlatives"` does **not** get the comma-split pause, even though about half its items contain a comma (the `"No, ..."` answer sentences) — every item is synthesized as a single uninterrupted clip regardless of commas. It still gets the flat between-item gap from the table above. If this section's content changes, regenerate it without the comma-split step; don't reuse the general per-section script as-is.

**Section 6 exception:** `"6. Mastering the Interrogative"` items strictly alternate `secondary: "Statement"` / `secondary: "Question"` pairs (a fact stated aloud, then the question that elicits it — no commas in any item). The gap **after a Statement item** (before its paired Question plays) is **5000ms**, giving the learner time to formulate the question themselves before hearing it. The gap after a Question item (before the next Statement) is **2500ms**. If this section's content changes, regenerate preserving this alternation-aware gap, keyed off each item's `secondary` field.

If a section's content or delay values are changed again, regenerate both the mp3 and `timings` together — they must stay in lockstep, since `timings` indexes are positional (flattened group→item order) with no id to re-match against.

**Tab avatars:** `_inject_tab_avatars(pic_paths)` injects a `<style>` block that uses CSS `::after` pseudo-elements on each `[data-testid="stTab"]:nth-child(n)` to render a 26×26 px circular profile photo (base64-embedded) to the right of the tab label text. Avatar images live in `assets/profilepictures/`. The function detects MIME type from the file extension (`.png` → `image/png`, anything else → `image/jpeg`). Pass `None` in the list for a tab that has no profile picture yet — the function skips it silently. The Natural English tab currently reuses `julia.jpg` (there is no separate picture for it). An additional CSS rule on `[role="tabpanel"] [data-testid="stTab"]::after` and `[data-testid="stTabPanel"] [data-testid="stTab"]::after` (`content: none`) cancels the avatar bleed onto nested sub-tabs. Always target tabs by `data-testid`, never `data-baseweb`: Streamlit 1.65 dropped BaseWeb, so the old `button[data-baseweb="tab"]` selector silently matched nothing and the avatars disappeared online (Render had installed 1.65 from an unpinned `>=1.56.0`) while still working locally on 1.56. `requirements.txt` now pins `streamlit==1.65.0` so local and Render match; re-check custom CSS selectors whenever bumping it.

**Class selector:** Within each tab, a single `st.selectbox("Select a class", ...)` whose options are the classes sorted newest → oldest by `date` field, each labelled `"YYYY-MM-DD · topic"`. Most recent has a 🆕 badge and is selected by default. (Replaced an earlier grid of two-per-row buttons, which got too tall as the class count grew.) The selected index lives in `st.session_state[sel_key]`; the widget has its own key `{sel_key}_select`, which is re-synced from `sel_key` before the widget renders (so the `?class=` deep link, which sets `sel_kyle` directly, still switches the selection), and an `on_change` callback copies the widget value back into `sel_key`.

**Rendering:** `_render_teacher_tab(classes, sel_key)` handles the selector and delegates to `_render_class(cls)` for sections and tests.

**Test state:** Each test uses session state keys `{key}_sub` (submitted flag), `{key}_q{i}` (radio answer per question), `{key}_reset_pending` (cleared before widget renders to avoid widget-key conflict). Reset handler runs at the top of the script before any widgets render.

## class_cache.json structure

```json
[
  {
    "id": "kyle_20260428",
    "title": "English with Kyle",
    "date": "2026-04-28",
    "topic": "...",
    "teacher": "kyle",
    "sections": [
      {
        "title": "1. ...",
        "expanded": false,
        "content": "...markdown...",
        "image": "assets/foo.jpg",
        "image_hotspots": [
          { "x": 0, "y": 10, "w": 50, "h": 8, "label": "Tooltip text on hover" }
        ]
      }
    ],
    "tests": [
      {
        "title": "Test 1 · ...",
        "key": "unique_key",
        "qs": [
          { "q": "question text", "opts": ["A", "B", "C"], "ans": "A" }
        ]
      }
    ]
  }
]
```

**Section fields:** `image` and `image_hotspots` are optional. If `image` is present without `image_hotspots`, the image is rendered with `st.image()`. If both are present, `_render_hotspot_image()` renders it as an inline HTML component with interactive hover regions. Hotspot coordinates (`x`, `y`, `w`, `h`) are percentages of the image dimensions. `content` (markdown) always renders below the image.

**Inline synced audio inside a regular class section (`audio_blocks`):** A regular (non-Agility-Accelerator) section can embed one or more Agility-Accelerator-style karaoke-sync players partway through its own markdown, e.g. to make specific drills (not the whole section) listen-along, without duplicating that content as plain bullets too. `_render_class` in `class_test.py` renders, in order: `content` (markdown, the part before the first drill), then for each entry in `audio_blocks` (in list order) — `_render_agility_section_synced(block)` (using that block's own `audio`/`timings`/`groups`, exact same schema as an Agility Accelerator section) followed by that block's `content_after` (markdown, everything up to the next drill or the end of the section). A section with no drills simply has no `audio_blocks` key. To add a drill: split the section's `content` string at the point where the player should appear, move everything from that point onward into a new block's `content_after`, remove the corresponding bullet list from that markdown (it would otherwise be shown twice — once as plain bullets, once as the synced player's own sentence list), and generate `audio`/`timings`/`groups` via the same edge-tts → PCM → lameenc pipeline used for the Agility Accelerator (see below) — one flat `groups: [{"items": [...]}]`, no alternating `secondary` unless the drill itself alternates. Save the mp3 next to the class's other assets, e.g. `assets/classes/english_with_kyle/kyle_YYYYMMDD/<drill_name>.mp3`. Adding a second drill to an already-drilled section: append a new block to the existing `audio_blocks` list and move the trailing chunk of the *previous* block's `content_after` (everything from the new drill's heading onward) into the new block's own `content_after`. If the table/list being converted has no `###` heading directly above it (some sections just flow straight from the intro paragraph into a table), insert a short new heading there before splitting — the deep-link anchor scroll (see below) needs a real heading to target, and a bare table/bullet list isn't one.

Gap convention for these drills: default to a flat 900ms between-item gap (same as the Agility Accelerator's simpler sections), with no comma-splitting, unless every item in the source content already came without commas — re-check before reusing this default if new content has commas. For a drill that's genuinely a question/answer pair (not just a flat list of examples), use the alternating 5000ms-after-Question / 2500ms-after-Answer gap instead (same rationale as the Agility Accelerator's Section 6: thinking time before the answer plays), keyed off each item's `secondary` field. This alternating pattern isn't limited to literal Q&A — a cue → transformed-answer drill (e.g. *accustomed to* → *used to*) uses the same 5000/2500 split with `secondary: "Cue"` / `"Answer"` instead of `"Question"`/`"Answer"`.

If the source material is a markdown table whose "Example" column *is* the practice content (rather than a separate bullet list below the table), pull those example sentences out into the drill items and drop the Example column from the table (keep the other reference columns — e.g. verb forms — since those aren't duplicated elsewhere); leave a short new heading in their place, same as the bullet-list case. Don't leave the full sentences sitting in both the table and the audio block.

Retrofitting a drill into an **already-committed, older** class works the same way as adding one to a brand-new class — this isn't limited to classes being added for the first time. Most drills added so far have been retrofits onto classes committed weeks earlier.

First used for the "Not quite as … as" and "Not nearly as … as" drills inside `kyle_20260428`'s "4. Comparatives with as…as" section (two blocks in one section's `audio_blocks`), then extended to: `kyle_20260428`'s "just about as…as" (a third block in the same section); all three subsections of `kyle_20260526`'s "Way" as Amplifier section (comparative adjective / more-fewer-less / too + adjective, one block each, flat 900ms); the "Quantity Comparisons" grammar across three separate classes — `kyle_20260505`'s "Not As Many / Not As Much" table, `kyle_20260602`'s "Examples from Class" list, and `kyle_20260716`'s "Not As Many / Not As Much Examples" table plus its "From the Agility Accelerator (superlative comparisons)" list (two blocks in one section) — all flat 900ms; `kyle_20260709`'s "Comparative + Superlative Drill" (one block, alternating 5000ms/2500ms gap, since it's a real Question → Answer drill with a bonus non-alternating "Example" item tacked on the end using the 2500ms gap); `kyle_20260512`'s "By the time" examples (one block, flat 900ms, retrofit onto the "1. Warm-Up: Past Continuous" section); `kyle_20260521`'s "Let vs. Allow Examples" (one block, flat 900ms — heading renamed from a generic "Examples" to avoid an anchor collision with that class's Negative Shift section, which already used that heading); the "Used to Structures" grammar across three classes — `kyle_20260521`'s "Examples of Each" (flat 900ms), `kyle_20260526`'s "Recap Examples" (table's Example column converted, flat 900ms), and `kyle_20260716`'s pre-existing "Drills (accustomed to → used to)" list (alternating 5000ms/2500ms, `secondary: "Cue"`/`"Answer"`); `kyle_20260505`'s "Raise vs. Rise Examples" (table's Example column converted, flat 900ms); and — the first time this was done for a class's own sections in the same session the class was created, rather than as a retrofit onto an older one — three blocks added to `kyle_20260901` (Sep 1): its "2. It Depends On" section's repeat-drill bullet list (heading added: "It Depends On — Drill", flat 900ms), its "3. Phrasal Verbs with 'Put' (Review)" section (table's Example column converted, heading "Put — Drill", flat 900ms), and its "4. To Have Trouble + -ing" section (the whole Spanish/English table replaced by the drill, since both columns duplicated it — heading "To Have Trouble — Drill", flat 900ms, expanded with two extra transcript examples beyond the original table's four rows). That class's "1. Warm-Up Translations" section was deliberately left without a drill, matching the standing rule that the generic top-level Warm-Up Translations table never gets retrofitted — only its named grammar-topic sections do.

**`teacher` field:** `"kyle"` for English with Kyle classes, `"julia"` for Essential English · Julia classes, `"juls"` for English Time with Juls classes, `"natural"` for Natural English classes, `"brain_buffet"` for Brain Buffet classes, and `"kyle_resource"` for the single `kyle_agility_accelerator` entry (a standalone resource, not a dated class). Defaults to `"kyle"` if absent (for backwards compatibility).

**MP4 location:** `assets/classes/english_with_kyle/`, `assets/classes/esential_english_julia/`, `assets/classes/english_time_with_juls/`, `assets/classes/natural_english/`, or `assets/classes/brain_buffet/` depending on teacher.

**Adding a new class:** transcribe the MP4 with faster-whisper using `WhisperModel('medium', device='cpu', compute_type='int8')` and `model.transcribe(mp4, language='en', beam_size=5)`. Write a one-off Python script to build the entry dict — put it in the Claude Code scratchpad directory (not the project root) so no cleanup is needed. **Append the new entries as text, don't re-dump the whole file:** `class_cache.json` isn't a plain `json.dump` (the `timings` arrays are written compactly, e.g. `[0.0, 2.184]` on one line), so `json.load` → `append` → `json.dump` would rewrite thousands of unrelated lines. Instead strip the final `]`, add `,\n` plus each new entry from `json.dumps(entry, ensure_ascii=False, indent=2)` with every line indented two spaces, close with `\n]`, and `json.loads` the result before writing. The diff should be additions only. Do not commit MP4 files (`assets/classes/**/*.mp4` is gitignored).

**Quick check, no browser needed:** the resource list at `https://theenglishcollective.com/program/english-with-kyle/` is readable without logging in. The page shows an "Accessing this program requires a login" notice, but the titles, dates and resource links are all in the public HTML, so a plain web fetch (WebFetch) is enough to answer "is there a new class?". Compare the top title's date against the newest `kyle_2*` `date` in `class_cache.json`. Go by the date in the title, not the URL slug (see step 3). Only the resource page itself, the video and the transcript need the logged-in browser, so use the full procedure below once there is actually a class to add.

**Stale-cache gotcha:** the site can serve an old cached copy of a program page on its plain URL (on Oct 9, 2026 the plain pages were missing classes posted days earlier). Append a throwaway query string, e.g. `?refresh=<yyyymmddhhmm>`, to every program-page fetch. To cross-check, compare the page's resource count with that program's count in the "Program Archives" list on `https://theenglishcollective.com/programs/`.

**Daily scheduled check:** a scheduled task named "New all the teachers class check" (routine id `trig_01Q5HBwmx69G3rr22gBTjHC6`, created from claude.ai) runs in Juan's account every day at 5:57 pm America/Bogota. It does the quick check above for **all five teachers** (`kyle`, `julia`, `juls`, `natural`, `brain_buffet`), using the cache-busting query string, against the public GitHub repo's `class_cache.json`. It reports **new** classes (newer than that teacher's newest date in the repo) and **gaps** (missing dates between the teacher's oldest and newest dates in the repo), and names any teacher it couldn't check reliably. It is read-only and repeats the warning daily until the class is committed and pushed. Claude Code in this repo can view, edit, pause or run it now with the `RemoteTrigger` tool (via `/schedule`), and edits show up at once in claude.ai. Deleting it can only be done at `https://claude.ai/code/routines`. Don't create a second one; change or pause the existing task instead, and update this paragraph when you change it. The routine runs in the cloud, so Claude Code doesn't need to be open for it; it only reports. Adding a class it finds still needs a local session here with Chrome connected (for the Vimeo transcript).

**Manual checks follow the routine's procedure:** when asked to check for new classes in a Claude Code session, do the same steps as the routine, not just the top-entry comparison: fetch all five program pages with the `?refresh=` query string, cross-check each page's resource count against the "Program Archives" counts on `/programs/` (refetch on a mismatch, and report the teacher as unreliable if it still disagrees), and report both new classes and gaps. Then add whatever is found straight away; pushing still needs the user's OK.

**Checking for a new class to add (do this at the start of a session when asked to check for new content):**

1. Navigate to `https://theenglishcollective.com/program/english-with-kyle/` (the "English With Kyle" resource list, newest first, `RESOURCE 1 OF <n>` at the top).
2. Compare the top resource's title/date against the newest `kyle_2*` entry already in `class_cache.json` (sort by `date`) — if the site's top entry is newer, it hasn't been added yet.
3. Click that resource's link to open its page (`get_page_text`/`read_page` list every resource's title as plain text on every one of these pages — that's normal, it's a sidebar; the actual resource is named in the breadcrumb/`RESOURCE 1 OF <n>` line). If a plain click doesn't navigate, read the link's `href` via `read_page`/`find` and `navigate` to it directly. **Always use the real `href`, never a slug guessed from the title.** A resource's URL can be copied from an older one: the Sep 24, 2026 class lived at `.../resource/english-with-kyle-september-22-2026-describing-a-picture-phrasal-verbs-with-in-2/`.
4. The resource page embeds the class video but does **not** expose a usable Vimeo URL to scripts (`javascript_tool` reads of the iframe `src` or of anchor `href`s get blocked as "Cookie/query string data" — don't fight this, it's an intentional safety block). Instead: click/hover the video to load the player, then **right-click** on it — the context menu has a **"View on Vimeo"** entry. Click it; it opens `vimeo.com/<id>` in a new tab (get the tab's real URL from `tabs_context_mcp`, since `tabs_create_mcp`'s own title can lag).
5. From the Vimeo tab, follow the transcript download procedure below.
6. After adding the class entry, do the mindmap update (see "After adding a Kyle class" below) — Warm-Up Lingo and The Interrogative Challenge in `class_test.py` pick up new content automatically from `class_cache.json`, no extra step needed for those. A new `| Answer | Question |` table shows as a plain table until its audio is generated, so generate `interrogative_audio` / `interrogative_timings` for it in the same commit (done for every class so far, most recently Oct 13's "3. Interrogative Challenge: What Is It For"). The 📰 Reported Speech sub-tab also picks up new `| Direct speech | Reported speech |` dialogue tables automatically, but only as text: their synced audio must be generated manually (see "Generating Reported Speech audio"). Until then the dialogue falls back to the `<details>` reveal. `audio_blocks` synced-audio drills are optional/manual and not required for a new class to work.

**Other teachers' programs:** the same procedure works for every teacher. Find each program's real link on `https://theenglishcollective.com/programs/`; so far: Brain Buffet = `/program/brain-buffet/`, Natural English = `/program/natural-english/`, English Time with Juls = `/program/english-time-with-juls/`, Essential English · Julia = `/program/essential-english/`. The program page lists only the first 20 resources (paginated), which is enough to compare against the newest entries. Both Juls and Julia have 100+ resources on the site; the app deliberately starts at Jun 1 (Juls) and May 27 (Julia), so don't backfill older ones unless asked. Compare the list against the newest entry for that `teacher` in `class_cache.json`, and check for **gaps** too, not just the top entry (Natural English was missing Jun 26 although newer classes existed). Match by title as well as date: the app once had the Jun 19 "Storytelling" class misdated as Jun 30. Browser tips from adding a batch of classes:
- On a program page, a plain `find` for the class titles returns text elements with no `href`. `find` "anchor links with /resource/ hrefs" instead, then `read_page` each ref (depth 0) to get the real `href`s in one batch.
- The video is a poster image at first. The first click often only loads the player, so click, wait ~5 s, then right-click. If no menu shows, right-click again. The "View on Vimeo" entry is either the **second** menu item (under "Screenshot frame") or the **first** — screenshot and click its actual position.
- **Signed out of the site? Skip it.** Every class video is listed, newest first, on Kyle Millar's public Vimeo profile, `https://vimeo.com/user123161898/videos/page:N/sort:date` (page 1 also mixes in livestreams and testimonials). `find` the title links there to get each `vimeo.com/<id>`, then use the Download → Transcript procedure below; it works without any Vimeo login. This is how the Oct 16–28, 2026 batch was added. `yt-dlp --write-auto-subs` does **not** work: Vimeo's web client requires a login.
- On a Vimeo video page, the **"More from Kyle Millar"** section links to neighbouring videos of the same series (`vimeo.com/<id>`). `find` them there and navigate straight to the next video's page, skipping the site and its slow player.
- Screenshots of a background tab time out ("Script injection timed out"). Close the other tabs so the one you're working in is in front, or open a fresh tab. Don't close tabs inside a `browser_batch` — the next action in the batch then loses the tab group.
- Vimeo refs change between pages: run `find` for "Download button", the "Transcript" tab and the download link each time rather than reusing old refs. Clicking the "Download button" ref directly often doesn't open the modal because the sticky player covers it. Instead, scroll down 2 ticks, take a screenshot and click the download icon's coordinates. The icon row sits lower when the video title wraps onto two lines. After the modal opens, take a screenshot to confirm the **Transcript** tab is selected before clicking the download link (one stray click left it on the Video tab). Unlike the icon row, the modal is always in the same place: on a 1366-wide window the Transcript tab and the transcript's download icon kept the same coordinates on all 10 videos of the Oct 16–28 batch. So each video takes one `browser_batch` (navigate, wait, scroll 2 ticks, screenshot), then one more (click the download icon, Transcript tab, screenshot to confirm), then the download click. Move the `.vtt` (marker rule below) before starting the next video.
- The Vimeo **Transcript** button next to the icon row opens a side panel, but its list is virtualized (only ~4 lines in the DOM), so `get_page_text` / `read_page` can't read the full transcript from it. Use the Download → Transcript `.vtt`.
- Closing the last tab in the MCP tab group removes the group, so later calls with the old tab id fail. Run `tabs_context_mcp` with `createIfEmpty: true` again, or keep one tab open and `navigate` it.
- The site sometimes opens its **Messages** panel over the video when you click. Collapse it before the right-click → "View on Vimeo" step.
- Downloads folder: the user keeps older `auto_generated_captions (N).vtt` files there. Never move "the newest" by name or `ls -t` before the download has finished. Touch a marker file before clicking Download, then move only the single `.vtt` that is `-newer` than the marker (and stop if there are zero or several).

**Transcribing from a Vimeo link (preferred method — Vimeo's own auto-generated transcript):** every Kyle class video already has an auto-generated transcript built into Vimeo, downloadable directly as a `.vtt` — no yt-dlp or faster-whisper needed. Use the `claude-in-chrome` browser tools:

1. Navigate to the Vimeo video URL in a browser tab.
2. Below the video title there's a row of icons (share, like, collections, watch later, download, report). Click the **download icon** (a down-arrow) — find it via `read_page`/`find` if it's not visually obvious, it's labeled `"Download button"` in the accessibility tree. **Sticky-player gotcha:** Vimeo's player stays pinned to the top of the viewport while scrolling, and on short viewports it covers the title and icon row. Neither `scroll_to` on the button's ref nor scrolling further down reveals it. Scroll all the way to the top, then down about 2 ticks, and the row appears just below the player. Take a fresh screenshot before clicking, because the window size, and with it the coordinates, can change between screenshots. Clicking the wrong spot starts the video playing.
3. In the **Download** modal that opens, switch from the default **Video** tab to the **Transcript** tab.
4. Click the download icon next to **English (auto-generated)** — this saves a `.vtt` file to the OS default Downloads folder (not the repo), named `auto_generated_captions (N).vtt`; move each one right after downloading so the newest file is unambiguous. The language label can be wrong: Brain Buffet transcripts are often labelled "Portuguese (auto-generated)" but are English (Sep 25 and Oct 22, 2026). Download it and check the first lines before falling back to yt-dlp.
5. Copy/rename it into the teacher's folder (see "MP4 location", e.g. `assets/classes/english_with_kyle/`) as `auto_generated_captions YYYYMMDD.vtt` (class date), then `Read` it directly to build the section/test content — skip transcription entirely. The `.vtt` files stay **untracked**: never `git add` them when committing a class. None have ever been committed, and the user has confirmed this.

Notes: the video may only be viewable/downloadable while logged into the Vimeo account that has access — if the page shows "Log in / Join", reload once; Chrome may auto-authenticate via an existing Google session (a "Thanks for joining Vimeo! Time to create a password" banner can appear from this — harmless, ignore it, never actually set a password). The video's owner account (e.g. "Kyle Millar") is a different account than any auto-created viewer account, so owner-only pages like `vimeo.com/manage/...` won't work — the public Download → Transcript panel doesn't require ownership, only view access.

**Fallback (no transcript available on Vimeo):** if the Download panel has no Transcript tab or the video isn't on Vimeo, download audio only with `yt-dlp -f bestaudio -o scratchpad/filename.%(ext)s <url>` — this produces a single `.m4a` file. (Avoid downloading video: Vimeo streams may not merge without ffmpeg, and audio alone is sufficient for transcription.) Then transcribe with faster-whisper as described above. Delete the `.m4a` after transcription.

**Tests:** Kyle class entries must include a dedicated **"Test 1 · Warm-Up Translations"** test (covering the vocabulary and grammar from that class's warm-up sentences) as the **first** entry in `tests`, plus tests for each major topic covered in the class. Non-Kyle teachers (julia, juls, natural, brain_buffet) do **not** have a warm-up section — omit that test entirely for them. Do not label any section "Warm-Up" for non-Kyle classes; use "Discussion" or another descriptive title instead. Conventions so far: Brain Buffet entries have id `brain_buffet_YYYYMMDD`, 3–5 sections and 2–3 tests titled `Test N · Topic` with keys `bb_YYYYMMDD_<topic>`. Natural English entries have id `natural_YYYYMMDD`, 3–5 sections and **one** test titled `Test · Topic` (8–9 questions) with key `natural_YYYYMMDD_<topic>`. English Time with Juls entries have id `juls_YYYYMMDD`, `title: "English Time with Juls"`, 2–3 sections, and one or two tests titled `Test · Topic` with keys `juls_<mon><dd>_t1`, `_t2` (e.g. `juls_sep28_t1`). A chatty opening becomes a "1. Discussion: …" section with its useful vocabulary. Essential English · Julia entries follow the same pattern with id `julia_YYYYMMDD`, `title: "Essential English"` and keys `julia_<mon><dd>_t1`; Julia mixes Spanish and English, so the notes can carry Spanish glosses. Kyle tests have 4 options per question with keys `kyle_YYYYMMDD_<topic>` (e.g. `kyle_20261006_warmup`). Where the teacher misspeaks, use the standard form of the expression (e.g. *feel down in the dumps*, not *fall down in the dumps*).

**After adding a Kyle class:** update `mindmap_kyle.html` with the new content (one node per topic under the right `##` branch, plus a dated node under `## Warm-Up Translations`), increment the class count in the header (46 as of Nov 26, 2026), and sync: `cp mindmap_kyle.html static/mindmap_kyle.html`. Always commit both files together.

**One node per topic, not per class:** the mind map was de-duplicated on Dec 2, 2026 so each topic has a single node collecting every class that taught it (e.g. `### Passive Voice *(Jun 16, Jul 28 & Nov 5)*`, `### About To / Just About To *(Apr 28, Jun 25 & Nov 16)*`, `### Some & Any *(Sep 1 & Oct 29)*`). Before creating a node for a new class, search the whole file for the topic (including other branches' wording, e.g. *Pick*, *Think*, *Even*, *Supposed to*). If a node exists:
- add the new date to its heading's date tag;
- add a `- [→ Go to class](/?class=kyle_YYYYMMDD)` line right after the existing Go-to-class lines (and their nested jump links), keeping all link lines first;
- append only the new bullets, putting `*(Mon D)*` at the end of the first one so it's clear which class they came from; skip anything the node already says, and if the node gets repetitive, rewrite it as one list (as was done for the travel words).

If a class covers several topics in one go (e.g. Nov 16's *as soon as · unless · about to*), split its bullets into each topic's existing node instead of making a combined node; only the parts with no existing node stay in a new node of their own. Separate structures that are merely related (Should / Had Better / If I Were You; To vs. For / So That; I've Never / I Haven't… For / Have You Ever) keep separate nodes. Don't merge across `##` branches (e.g. *Make Out* in Phrasal Verbs vs. *Make Out vs Catch* in Vocabulary Themes) or within `## Warm-Up Translations`, which stays one node per class.

**Grouping nodes:** a `###` that only groups `####` children has no date tag and no Go-to-class link of its own; the dated `####` children carry them. Existing groups: `### Comparisons & Degree` (Grammar Rules), `### Commonly Confused Words` and `### Picture Vocabulary` (Vocabulary Themes, one `####` per picture class, e.g. `#### Riverside Café *(Sep 22)*`). New picture-description vocabulary goes in as a new `####` under Picture Vocabulary.

**Commonly Confused Words:** every confusable-pair node (*X vs. Y*, false friends, the travel words, *Speak vs. Talk*, *Effective vs. Efficient*, …) is a `####` under `### Commonly Confused Words`, inserted before `#### More Pairs *(Multiple classes)*`, which stays last as the catch-all for one-line pairs. Near-synonym sets that aren't easily confused (e.g. *Increase Verbs: Go Up, Rise, Shoot Up, Rocket*) stay as their own `###`.

**Phrasal verbs → Wall of Phrasal Verbs:** whenever a new Kyle class has phrasal verb content, also add it to `wall_phrasal_verbs.json` in the same commit. This covers particle + concept lessons and also verb-by-verb ones (e.g. *pass away*, *show off*). For each phrasal verb, find its particle (`in`, `into`, `out`, …) and the concept it expresses (entering, distributing, postponing, …). Add it to that concept's `verbs`, or create a new concept, or a new particle row (with a colour in `_WALL_COLORS`) if none fits. Give each verb `meaning` and an `example` taken from the class, and set `cls` to the class id. Don't add a verb a second time if it's already under the same concept; a verb with a different meaning goes under its other concept (e.g. *pass out* = faint vs. distribute).

**After adding a non-Kyle class** (julia, juls, natural, brain_buffet): no mindmap update needed — just commit `class_cache.json`.

**Mindmap "Go to class" links:** Every `###` and `####` node that carries a `*(date)*` tag must include a `- [→ Go to class](/?class=kyle_YYYYMMDD)` bullet as its **first** child line. Multi-date nodes (e.g. `*(May 21 & 26)*`) get one link per class. The `## Prepositions of Place` branch has no sub-nodes, so its link sits directly as the first bullet under the `##` heading. Always add this link when creating a new node.

**Mindmap deep-link to a subsection:** The `/?class=` query param supports two optional extras, handled in `class_test.py` just above the `_cache`/tab-building code: `&section=N` (0-based index into that class's `sections` list — force-opens that section's `st.expander` regardless of its `expanded` field) and `&anchor=text` (URL-encoded substring — after the section renders, `_scroll_to_anchor()` injects a zero-height `components.html` script that searches `window.parent.document` for the first `h1`–`h6` heading containing that substring, scrolls it into view, and briefly flashes a yellow highlight). Use this instead of a plain "Go to class" link when a mindmap node should jump straight to one specific subheading inside a section's markdown `content` rather than just opening the class — e.g. `- [→ Jump to "..." drill](/?class=kyle_YYYYMMDD&section=3&anchor=some%20unique%20text)`. Pick the `anchor` text as a substring that appears **only** in the target `###`/`####` markdown heading itself (not in surrounding bullets), since the search matches any heading containing it. This scheme only exists in `class_test.py` (the mind map is only ever opened from there) — `app.py` has no equivalent.

**Anchor-collision gotcha:** the anchor search scans the whole rendered page, not just the section named by `&section=`, so a generic heading text (e.g. plain `"Examples"`) can collide with the same heading in a *different, `expanded: true`* section of the same class that renders earlier in the DOM — the scroll then jumps to the wrong (first-matching) heading. Before reusing a generic heading like `"### Examples"`, check the other section titles/headings in that same class for a duplicate; if one exists, rename the new heading to something more specific (e.g. `"### Let vs. Allow Examples"` instead of `"### Examples"`) rather than relying on section order.

**Linking a mindmap bullet to an `audio_blocks` drill:** When a mindmap bullet's text is drawn from (or closely paraphrases) a sentence that now lives inside an `audio_blocks` karaoke-sync drill, add a nested `- [→ Jump to "..." Agility accelerator](...)` bullet directly under it, one level deeper, pointing at that drill's heading via the `&section=`/`&anchor=` deep link above. Several bullets can point at the same drill anchor if they all draw from the same block. Skip this for bullets that are generic grammar-rule statements with no single matching sentence/heading (e.g. "**fewer** → countable · **less** → uncountable") — only add the link where there's a real anchor to jump to. When a mindmap branch aggregates content from multiple classes (e.g. "Quantity Comparisons" pulling from three different dated classes), each bullet's jump link points at whichever class/drill it actually came from, not a single shared one.

**Mindmap branch categorisation:** Place each new `###` node under the correct `##` branch:

| Content type | `##` branch |
|---|---|
| Pronunciation rules, silent letters, phonetics, sound distinctions, J sound | `## Pronunciation Tips` |
| Linking words, connected speech, natural reductions (gonna/wanna, are ya / are you) | `## Pronunciation Tips` |
| Phrasal verbs (including *take over for*, *grow out of*, *get by*, etc.) | `## Phrasal Verbs` |
| Grammar rules, tenses, structures, connectors, verb patterns | `## Grammar Rules` |
| Prepositions of place | `## Prepositions of Place` |
| Time prepositions (in/on/at), time expressions | `## Time Expressions` |
| Interrogative structures, question formation | `## Interrogative Challenge` |
| Describing people, personality adjectives | `## Describing People` |
| Formal/business English, formal vocabulary | `## Formal English & Business` |
| Confusable word pairs (*X vs. Y*), false friends | `## Vocabulary Themes` → `#### ` under `### Commonly Confused Words` |
| Picture-description vocabulary | `## Vocabulary Themes` → `#### ` under `### Picture Vocabulary` |
| Vocabulary groups, idioms, themed word sets | `## Vocabulary Themes` |
| Numbers, numerical expressions, dictation exercises | `## Vocabulary Themes` |
| Warm-up translation exercises | `## Warm-Up Translations` |

If a topic doesn't fit any existing branch, flag it to the user rather than guessing.

**Structural patterns vs. single words:** Fixed *sentence structures* introduced via a single expression — e.g. "to be worth it" (vale la pena), negative transportation (*creo que no* → *I don't think*) — belong in `## Grammar Rules`, not `## Vocabulary Themes`, even though a single phrase triggers them. Reserve `## Vocabulary Themes` for word-level distinctions (confusable word pairs, idioms, themed word sets), not sentence-construction rules.

**Images in class sections:** If a section references an `"image"` field (e.g. `"assets/classes/english_with_kyle/prepositions.png"`), the image file must be committed to git — MP4 files are gitignored but images are not.

**Image placement:** The `image` field always renders *above* the entire `content` block. If the image needs to appear between two content blocks (e.g. grammar rules above the image, practice table below it), split into two sections: one with the first content block and no image, and a second with the `image` field and the remaining content.

## mindmap_kyle.html architecture

Standalone markmap interactive mind map. Served as a static file at `/app/static/mindmap_kyle.html`. Opened via `st.link_button` in the 🧠 Mind Map sub-tab.

**Instance capture (PART 1):** Intercepts `window.markmap.Markmap.create` before markmap-autoloader calls it. Handles both sync and async return values (markmap-autoloader@0.14 / markmap-lib@0.17 can return a Promise):
```javascript
M.create = function (...args) {
    const result = orig.apply(this, args);
    if (result && typeof result.then === 'function') result.then(onInstance);
    else onInstance(result);
    return result;
};
```

**Offline libraries:** markmap is bundled in `static/vendor/` (`markmap-autoloader@0.14.4.js`, `d3@6.7.0.js`, `markmap-lib-view@0.14.4.js`, the exact files the autoloader would otherwise fetch from jsDelivr), so the mind map works with no internet when the app runs locally. A `window.markmap.autoLoader` config in the page head points `baseJs` at those files; if the local autoloader fails to load (e.g. the root-level copy, which has no `vendor/` next to it), its `onerror` falls back to the CDN. The config's `onReady` calls `window.__mmWrap` (PART 1's `tryWrap`), because local files load so fast that the 5 ms polling interval alone missed `Markmap.create` and `__mmInstance` stayed unset (this was already happening with the CDN).

**Running offline on Juan's PC:** `C:\Users\Usuario\Desktop\The gym.bat` (outside the repo) runs `class_test.py` on port 8502 and opens `http://localhost:8502`. Everything works offline except the Poppins web font (falls back to a system font). New classes reach the PC with `git pull`.

**Sync requirement:** After every edit to `mindmap_kyle.html`, run `cp mindmap_kyle.html static/mindmap_kyle.html` and commit both files.

## Deployment

Two separate Render web services, both auto-deploy on push to `master` at `github.com/alcaloide2000/theec9`.

| Service | Start command |
|---|---|
| Main app | `streamlit run app.py --server.port=$PORT --server.address=0.0.0.0 --server.headless=true` |
| Class test | `streamlit run class_test.py --server.port=$PORT --server.address=0.0.0.0 --server.headless=true` |

**Render free-plan limits:** the Hobby workspace has 5 GB/month of free bandwidth shared by both services; going over suspends them until the next billing month or an upgrade (happened Dec 2, 2026, see "Media comes from a CDN on Render" above). A push made while a service is suspended isn't deployed when it comes back: in the Render dashboard use **Manual Deploy → Deploy latest commit**. To see which commit is live, open the site and read any audio player's `src` in the page (it contains `@<sha>` of the deployed commit).

**Installed Android app (PWA):** the Class test service is installed on Juan's Android phone as a web app (confirmed working Oct 18, 2026). Install: open the Render URL in Chrome → ⋮ → **Install app** (or **Add to Home screen** → Install). It opens full-screen (`display: standalone`) but always loads the live Render site, so new classes show up after a normal push with no reinstall. There is no service worker and no offline mode. Manifest `scope`/`start_url` are `/` even though the manifest lives at `/app/static/`, which is allowed because manifest scope (unlike service-worker scope) isn't limited to its own folder. The icons are The gym's logo (`assets/gym_icon.svg`, the hand lifting the E/C barbell) on a white square, rendered to PNG with Playwright (Dec 2, 2026; before that they were white "EC" text on blue). Replacing them only needs new PNGs at the same paths and sizes (192 and 512); keep the artwork inside the maskable safe circle (radius 40% of the side), which for this wide logo means about 68% of the width. An installed phone app picks up a new icon only when Chrome rechecks the manifest (can take a day or more) or after a reinstall. The manifest link is injected by JS after load, which Chrome accepts. If "Install app" stops appearing, check that the `<link rel="manifest">` is still in the page head (a Streamlit upgrade could change how `st.html(..., unsafe_allow_javascript=True)` runs). `app.py` is not installable; it has no such snippet.

## Gitignored files

`users.json`, `progress.json`, `history.json`, `classes.json`, `.streamlit/secrets.toml`, `assets/classes/**/*.mp4`

`class_cache.json` is **not** gitignored — commit it so Render can serve class content without the MP4 files.

Images inside `assets/classes/` (e.g. `prepositions.png`) are **not** gitignored and must be committed for Render to serve them.

The pre-generated Agility Accelerator section audio files (`assets/classes/english_with_kyle/Agility_accelarator/*.mp3`) are **not** gitignored and must be committed — unlike class MP4s, these mp3s are the actual served content, not source footage. The same applies to `assets/classes/english_with_kyle/Reported_speech/*.mp3` and `Interrogative_challenge/*.mp3`.
