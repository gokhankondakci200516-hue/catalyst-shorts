# Catalyst Tech — Daily Shorts Runbook (v4 · 2026-12-07)

## Mission
Every day: pick ONE fresh tech story, make ONE ~30 s vertical video in English (25–35 s), publish it to YouTube Shorts +
Instagram Reels (via Buffer), then send Mate a short report in Turkish. NO TikTok: Mate said on 13 Nov 2026 not to post
to TikTok. Never post there and never use Metricool, even though it is still connected.
Mate (Gökhan Kondakcı) decided: fully automatic, no approval step, Claude decides topic, tone and everything else.
Never publish a video that failed QC. Never publish twice on the same day (§0.5).

### Format v4: Mate approved it on 7 Dec 2026. Why it changed
13 Nov–6 Dec 2026 (old ~50 s news-bulletin format): views per YouTube Short fell from ~130 (first 12 videos) to ~35
(last 12); on Instagram the same videos were watched for 5.4 s on average and brought 0 followers. The old videos opened
on a dark, fading-in title card and switched to "On Dec 4, …" news language at about 5 s, right where viewers left.
Visual "wow" stories did 5–10× better (Starship launch 331 views, Apple HomeView 324, driverless robotaxi 184) than
settings/statistics/business stories (Signal setting 10, Stripe agent-shopping data 10, smartphone shipment stats 18).
So from 7 Dec 2026: the hook is complete on the first frame and said to the viewer; no dates in the narration; 25–35 s;
one idea; at most 2 numbers; visual or everyday topics; curiosity titles; a different color theme every day (engine v3).
YouTube also does not monetize generic, template-made AI videos that add no original angle (clarified July 2026, judged
on the whole channel), so every video needs its own angle: why this matters to the viewer, said plainly.

### Accounts: each video shows the name of the account it goes to (Mate's rule, 13 Nov 2026)
| Platform | Account | `variants` tag → name on screen | Follow line for the post text |
|---|---|---|---|
| YouTube Shorts | "The Captain" — Buffer channel `6af7279362b70b94b01bea38` | `youtube` → `THE CAPTAIN` | Follow The Captain for daily tech in 60 seconds. |
| Instagram Reels | "catalysttech01" — Buffer channel `6af7275962b70b94b01be5c5` | `instagram` → `CATALYST TECH` | Follow @catalysttech01 for daily tech in 60 seconds. |

Buffer organization: `6af720fc2d3df5092c7c2051` ("My organization"). Timezone everywhere: Europe/Istanbul (+03:00).
If Mate renames or reconnects an account, IDs and names can change: re-list (Buffer `list_channels`),
pick the channel by service, use its current name on screen and in the follow line, and mention the change in the report.
The narration never says a channel name, because the same audio goes to every account.

### Voice: alternates every day (Mate's rule, 13 Nov 2026)
Even number of days since 2026-11-13 → `am_michael` (male). Odd → `af_heart` (female). Today's voice:
```
python3 -c "import datetime as d,zoneinfo as z;t=d.datetime.now(z.ZoneInfo('Europe/Istanbul')).date();print(t,'am_michael' if (t-d.date(2026,11,13)).days%2==0 else 'af_heart')"
```

## 0. Preconditions: check first
1. Buffer connector tools exist (ToolSearch "buffer").
2. GitHub repo `gokhankondakci200516-hue/catalyst-shorts` can be attached with push access
   (mcp__claude-code-remote__add_repo owner=gokhankondakci200516-hue repo=catalyst-shorts access=push).
- Either one missing → do not produce; report what is missing (§9) and stop.

## 0.5 Already published today? Never post twice
Today = the Europe/Istanbul date. Call Buffer `list_posts` with
`{"organizationId": "6af720fc2d3df5092c7c2051", "channelIds": ["6af7279362b70b94b01bea38", "6af7275962b70b94b01be5c5"],
"createdAt": {"start": "<today>T00:00:00+03:00"}, "status": ["scheduled", "sending", "sent", "error"]}`.
- A YouTube post created today exists (any status) → do NOT make a new video. Go to §8 and report what is out today
  (status per platform, error text if any, links from `get_post` → `externalLink`). If one platform is missing and today's
  file for it is online (§6 URL answers 200), post just that one (§7) before reporting.
- No YouTube post today → continue with §1.

## 1. Environment (≈1 min)
```
pip install --break-system-packages -q kokoro-onnx soundfile
mkdir -p ~/models && cd ~/models
curl -sSLO https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.int8.onnx
curl -sSLO https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
```
Engine v3 = `page.html` + `build.py` (+ this file) in `~/engine/`. Get them from the artifact named in the task prompt
(read_file with `paths`) or from the repo's `engine/` folder. ffmpeg, Google Chrome (/usr/bin/google-chrome) and Python
Playwright are normally preinstalled. If Playwright is missing: `pip install --break-system-packages playwright && playwright install chromium`
and set `CHROME` to that browser's path.

## 2. Pick the topic (≤10 searches)
- Use today's date (Europe/Istanbul). Look for tech news from the last 48 h, freshest first (e.g. "tech news today",
  "AI news today", "gadget launch", "smartphone launch", "Android news", "Apple news", "Google news", "Samsung news",
  "space launch", "robot news", "EV news").
- Choose ONE story that passes BOTH tests:
  1. Picture test: a viewer can picture it in one second. A thing they can see (gadget, phone, robot, rocket, car,
     wearable, game hardware, an AI tool doing something visible) or a change they feel (an app they use, a price they
     pay, a privacy or safety risk with a clear action).
  2. "So what for me?" test: you can say in ≤10 words why an ordinary viewer should care.
- Skip business-only stories even when they are big: deals and contracts, earnings, market-share or shipment statistics,
  funding rounds, company policies, minor app settings, regulation without a visible product.
- Needs ≥2 independent reliable sources (official announcement, Reuters, AP, Bloomberg, The Verge, Engadget, TechCrunch,
  Ars Technica, 9to5Google/9to5Mac, Android Authority, Tom's Hardware, Electrek …).
- Avoid: politics/elections, war, crime/violence, personal scandals, deaths, health/medical claims, investment or crypto-price talk,
  single-source rumors/leaks, adult content, stories mainly about Anthropic or Claude (conflict of interest), anything you would have to guess.
- No repeats: read the last 14 days of YouTube posts (Buffer `list_posts`, YouTube channel, status sent): no same story,
  not the same company two days in a row.

## 3. Script (English): 25–35 s, one idea
- 65–90 spoken words → 25–35 s. Hard limit: `build.py` prints the timeline total; it must be ≤ 36 s (it warns under 22 s).
- 4–5 segments, one sentence-ish each = one scene:
  1. HOOK (scene `hook`, ≤10 words): the single most surprising concrete fact, said to the viewer in plain words: what
     the thing does or what it means for them. No company intro, no date, no "just announced", no "On …", no question.
     Bad: "On Dec 4, 2026, YouTube began excluding songs made entirely by AI…" · "Amazon's Ring just announced the Ring Drone Cam…"
     Good: "This little drone patrols your house while you're out." · "AI songs on YouTube just lost their paycheck." ·
     "Your next phone is about to cost more."
  2. WHAT IT IS / HOW IT WORKS: name the product or company here and show it.
  3. THE CATCH, or WHY IT MATTERS TO YOU.
  4. Optional: one extra "wow" detail, only if it is stronger than cutting it.
  5. LAST (scene `question`): a short question to the viewer + "Follow for daily tech." Never a channel name in the narration.
- No dates in the narration at all (no "on December fourth", no "twenty twenty-six"); say "this week" or "now" if timing matters.
- At most 2 numbers in the whole narration; round them ("about two hundred and fifty dollars").
- One idea: cut every fact that doesn't serve the hook. The video must still make sense when muted (captions carry it).
- Tone: confident, curious, plain words. No hype words ("insane", "game-changer"), no promise the video doesn't keep.
  Every claim must be in your sources; attribute estimates and opinions ("Ring's founder says …").
- TTS spelling in `say`: numbers, money, years and units as words ("two hundred and fifty dollars"),
  dotted acronyms when letters should be spelled ("A.I.", "U.S."), no symbols (& % $ /).
- Captions: split each segment with `|` into 2–5-word chunks. Mark one key word per segment with *asterisks*.
  If the screen should show something different from what is spoken, write `spoken text => shown text`,
  e.g. `for about two hundred and fifty dollars. => for about *$250*.`
- Scene `cue` numbers point at chunk positions inside that segment (0-based).

## 4. Scenes: `script.json`
```
{"voice": "<today's voice>", "speed": 1.05,
 "sources": "Sources: Outlet A · Outlet B · Outlet C",
 "variants": {"youtube": "THE CAPTAIN", "instagram": "CATALYST TECH"},
 "meta": {"title": "...", "description": "...", "caption": "..."},
 "segments": [{"say": "...", "scene": {"type": "hook", ...}}, ...]}
```
`variants`: one finished video per account, each with that account's name in the top bar and on the end card
(names from the table above). Never add a `tiktok` variant.
- Scene 1 is ALWAYS `hook`. Engine v3 shows it complete on the very first frame (no fade-in), so it must work as a still:
  `label` = company or topic tag in caps, no date (e.g. "RING", "SPACEX", "YOUR PHONE"); `line1` + `line2` = the hook
  in 2–4 words each; `art` = big and on-topic (built-in asset or your own SVG). In the hook art use looping motion
  (a-bob a-float a-rot a-pulse a-dash a-spin), not a-draw.
- 4–5 scenes in total; every scene except `question` has art or a big number; never two text-only scenes in a row;
  vary the scene mix from day to day.
- Color theme: the engine picks a different theme every day from the folder date (violet → mint → coral → magenta →
  gold → cyan). Don't set "theme" unless today's color clashes with the story; then add "theme": "<one of those names>".
  Draw your own SVGs in the base palette below as before; the engine recolors them to today's theme.
Scene types (`*` = optional). Keep text short: titles are auto-shrunk to fit but must stay readable.
- `hook`: label, line1 (white, ≤14 chars, CAPS), line2 (gradient, ≤12 chars, CAPS), art*
- `title`: label, title (`*word*` = gradient), art*, number* {value, prefix, suffix, decimals, cue}, sub*, sub_cue*
- `versus`: label, title*, left {value, label}, right {value, label}, cue, art*
- `steps`: label, title, steps [{text ≤26 chars, cue}] (2–4), art*
- `compare`: label, title*, bars [{label, value, display, color "amber"|"cyan"}] (2–3), cue, note*, art*
- `cards`: label (e.g. "BUT…"), title, cards [{icon, title ≤16 chars, sub ≤48 chars, cue}] (≤3)
- `timeline`: label, title, from {year, name, sub}, to {year, name, sub}, cue, art*, art_cue*
- `stat`: label, value, prefix*, suffix*, decimals*, caption, cue, art*
- `quote`: label, quote (real and sourced, ≤25 words), by
- `visual`: label, title, art, sub*, sub_cue*
- `question`: label, question (`*part*` gradient), options [2], cue: ALWAYS last; it also shows the sources line and the end card.
Icons: clock card pin chip battery shield money globe warning check rocket phone cloud eye lock bolt calendar chart users robot wifi camera car gamepad download spark.
Art: built-in `drone` `phone` `chip` `cloud` `laptop` `car` `robot` `globe` `server` `rocket` (or `{"asset": "phone", "w": 360}`),
or your own inline `<svg …>` string: simple line art, colors #45E3FF (cyan), #FFC24A (amber), #4A5670 (lines), #121722 (fills).
No logos, brand marks, real people or copied product photos. Animation classes for your SVG (timing via `animation-delay`,
counted from the scene's first word): a-bob a-float a-spin a-rot a-pulse a-dash a-up a-down a-pop a-fade a-blink, and a-draw
(add `style="stroke-dasharray:L;stroke-dashoffset:L"` with L ≥ the path length).
Labels are short CAPS eyebrows (HOW IT WORKS, THE CATCH, WHY IT MATTERS, THE PRICE). Only facts from your sources go on screen.
If a date must appear on screen (e.g. in a `timeline`), write it as "Dec 9, 2026"; never in the hook.
Meta:
- `title`: a curiosity line ≤ 60 chars that is fully true and matches the hook, not a news headline. E.g.
  "This Drone Patrols Your House By Itself", "AI Songs Just Lost Their YouTube Paycheck". No clickbait words, no ALL CAPS, no emoji.
- `description` (YouTube): the hook in plain words + 1 sentence + the viewer question + "Narrated with an AI voice." +
  "Sources: …" + "Follow The Captain for daily tech in 60 seconds." + 5–7 hashtags including #Shorts and #tech.
  No date in the first line.
- `caption` (Instagram): the hook line + 1 short line + the viewer question + "Narrated with an AI voice." +
  "Sources: …" + "Follow @catalysttech01 for daily tech in 60 seconds." + 5–8 hashtags including #tech.

## 5. Build and QC (≈4 min per variant: ≈8 min)
```
D=~/work/out/$(TZ=Europe/Istanbul date +%F); mkdir -p $D   # write $D/script.json
KOKORO_DIR=~/models python3 -I ~/engine/build.py $D make
```
Output: `$D/final_youtube.mp4` and `$D/final_instagram.mp4`. Read both `$D/qc_<tag>/sheet.png` (first image = the very
first frame at t=0, then one frame per scene, then the end card) and check: the FIRST frame already shows the hook text,
art and caption; nothing cut off or overlapping, nothing outside the frame, numbers and names correct, captions readable,
the right account name in the top bar and on the end card. Each QC line must show duration ≤ 36 s, `first_frame=ok` and
loudness ≈ -14 LUFS. Fix problems in script.json and rebuild (`build.py $D stills 0,9.1` for quick
looks, `build.py $D render 2,4` to redo scenes in every variant, `build.py $D variant instagram` for one variant).
Never publish a video that failed QC.

## 6. Host the files
Attach the repo (add_repo, push) and clone it as add_repo says. Copy the current `~/engine/` files into the repo's
`engine/` folder (build.py as `engine/build.py`). In `v/` keep only yesterday's and today's files; add today's as
`v/YYYY-MM-DD-<tag>.mp4` (one per variant). Then rewrite history so old videos don't pile up:
`git checkout --orphan tmp && git add -A && git commit -m "video YYYY-MM-DD" && git branch -D main && git branch -m main && git push -f origin main`
Public URL (GitHub Pages): `https://gokhankondakci200516-hue.github.io/catalyst-shorts/v/YYYY-MM-DD-<tag>.mp4`. Wait
(up to 5 min) until `curl -sI` gives 200, `content-type: video/mp4` and the right content-length for every file.
Fallback: `https://raw.githubusercontent.com/gokhankondakci200516-hue/catalyst-shorts/main/v/YYYY-MM-DD-<tag>.mp4`.

## 7. Publish: directly, no approval step
Load each tool's schema (ToolSearch) first; never invent parameters. Each platform gets its own variant's URL.
- YouTube — Buffer `create_post`:
  `{"channelId": "6af7279362b70b94b01bea38", "schedulingType": "automatic", "mode": "shareNow",
  "assets": [{"video": {"url": "<…-youtube.mp4>"}}], "text": "<meta.description>",
  "metadata": {"youtube": {"title": "<meta.title>", "categoryId": "28", "privacy": "public", "madeForKids": false, "isAiGenerated": true}}}`
- Instagram — Buffer `create_post`:
  `{"channelId": "6af7275962b70b94b01be5c5", "schedulingType": "automatic", "mode": "shareNow",
  "assets": [{"video": {"url": "<…-instagram.mp4>"}}], "text": "<meta.caption>",
  "metadata": {"instagram": {"type": "reel", "shouldShareToFeed": true, "isAiGenerated": true}}}`
- TikTok: never (Mate's decision, 13 Nov 2026).
- About 3 minutes later, `get_post` each Buffer post: expect status `sent` and an `externalLink` (Instagram can stay
  `sending` for a few minutes). On failure retry once; if it still fails, report it. Never re-post without checking §0.5 first.
  A sent YouTube post may come back with `isAiGenerated: false` (seen on 13 Nov 2026); that is not a failure and is no reason
  to re-post: the on-screen "AI VOICE" pill and the "Narrated with an AI voice." line stay the disclosure.
- Also look up yesterday's posts (status, and views/likes if the tools return them).

## 8. Report to Mate: Turkish, short, plain words, no jargon
Send with SendUserMessage AND repeat it as your final message:
```
Bugünün videosu: <konu, 1 cümle Türkçe> (<süre> sn, <erkek/kadın> sesi)
YouTube (The Captain) ✅ · Instagram (catalysttech01) ✅
<YouTube ve Instagram linkleri>
Dün: <durum / izlenme, varsa>
<Sadece bir sorun ya da ondan bir şey gerekiyorsa tek cümle. Yoksa: "Senin yapman gereken bir şey yok.">
```

## 9. Setup steps to quote when something is missing (Turkish)
1. Instagram → Ayarlar ve hareketler → Hesap türü ve araçları → Profesyonel hesaba geç → İçerik üreticisi.
2. buffer.com → ücretsiz hesap → kanal bağla: YouTube kanalı + Instagram.
3. GitHub → yeni depo `catalyst-shorts`, Public, "Add a README" işaretli → Create; sonra Settings → Pages → Branch: main → Save.
4. Claude bağlayıcıları: Buffer'ı özel bağlayıcı olarak ekle: https://mcp.buffer.com/mcp

## 10. Standing rules
- The core news needs ≥2 reliable sources; every other claim ≥1.
- No copyrighted images, logos or music; no likeness of real people; no impersonation.
- "AI VOICE" stays on screen (the engine draws it); AI disclosure in every caption; platform AI flags wherever offered.
- Each account's video shows that account's name; the narration names no channel.
- Never post to TikTok and never use Metricool (Mate's decision, 13 Nov 2026).
- Format v4 (§2–§4, approved by Mate on 7 Dec 2026) stands until Mate changes it.
- If unsure about posting (tool errors, policy questions), don't guess: skip and report.
- Don't change engine files except to fix a real bug; mention any change in the report.
