# Voice-to-text on your Mac — setup + a 15-minute test to find *your* best engine

You're going to talk to your Mac instead of typing. The app is **VocaMac** — free, open source, and it runs entirely **on your own machine**. Nothing you say is uploaded anywhere, ever. No account, no subscription, no cloud.

Here's the honest part: there is no single "best" speech engine. There are several, they're each strong at different things, and which one hears *your* voice best is a question only your voice can answer. So this page does two things — gets you installed, then gives you a short test that settles it with evidence instead of opinion.

Budget about 15 minutes end to end. Most of it is downloads running in the background.

---

## Step 0 — Check your Mac (30 seconds)

Click the  in the top-left corner → **About This Mac**. Look at the **Chip** line.

- **Apple M1 / M2 / M3 / M4 (or anything starting with "Apple")** → you can use every engine. Do the whole page.
- **Intel Core i5 / i7 / i9** → the Parakeet engine won't run on your machine at all (it needs Apple's Neural Engine). **Skip every mention of Parakeet below** and go straight to Whisper. Everything else on this page still applies, and Whisper will serve you well.

Tell Steve which one you have before you start — it changes what we're testing.

---

## Step 1 — Install (2 minutes)

**The simple way:**

1. Go to **https://github.com/VocaHQ/vocamac/releases**
2. Download the file named `VocaMac-x.x.x-arm64.dmg` (the newest one at the top).
3. Open it, drag **VocaMac** into your **Applications** folder.
4. Open Applications and launch VocaMac.

The app is signed and notarized by Apple, so macOS will open it without any scary warnings. If you see one, you downloaded from the wrong place — go back to the link above.

*If you're comfortable in Terminal, `brew tap vocahq/vocamac && brew install --cask vocamac` does the same thing and makes updates a one-liner. Not required.*

VocaMac lives in your **menu bar** (the strip at the top of your screen), not in the Dock. Look for its icon up there.

---

## Step 2 — Permissions, in this exact order (3 minutes)

**Read this bit carefully — the order matters, and getting it wrong is the #1 reason people think the app is broken.**

VocaMac needs three permissions from macOS. Go to  → **System Settings** → **Privacy & Security**, and turn VocaMac ON in each of these:

1. **Microphone** — so it can hear you.
2. **Accessibility** — so it can type the text into whatever app you're in.
3. **Input Monitoring** — so it can notice when you press your dictation key.

Then — and this is the part everyone skips:

> ### ⚠️ Quit VocaMac completely and reopen it.
>
> Click the VocaMac icon in your menu bar → Quit. Then launch it again from Applications.

**Why:** the app checks for these permissions once, at the moment it starts. If you grant them while it's already running, it never notices, and your dictation key will do absolutely nothing — forever — no matter what else you change. A restart fixes it in five seconds. Without the restart you can spend an hour on a problem that isn't real.

---

## Step 3 — Set your dictation key (1 minute)

Menu bar icon → **Settings** → **Hotkey** → **Record**, then press the key (or key combination) you want to use.

Pick something you'd never hit by accident while writing. Good options: **Right Option**, **F5**, or a combo like **Control-Option-Command-D**. Avoid anything you use in Word, Gmail, or your browser.

Also set **Activation** to whichever feels better to you:
- **Hold to talk** — hold the key down the whole time you're speaking, release to finish.
- **Single press toggle** — tap once to start, tap again to stop. Better for long dictation; your finger gets tired holding a key for two minutes.

Try it once on something harmless (a new email you won't send). Press the key, say "testing one two three," release. Words should appear.

---

## Step 4 — Download both engines (5 minutes, mostly waiting)

This is the part that makes the test possible. Go to **Settings** → **Model**.

You'll see the models grouped by engine. Download **two** of them:

| Download this | Where it is | Size | What it is |
|---|---|---|---|
| **Parakeet v3 (Multilingual)** | under *Parakeet* | ~700 MB | NVIDIA's engine. Very fast, runs on Apple's Neural Engine. Handles 25 European languages including Polish. *(Skip if you're on an Intel Mac.)* |
| **Large v3 Latest (Compact)** | under *Whisper* | ~626 MB | OpenAI's Whisper. Slower than Parakeet, widest language coverage, and the only engine here that lets you feed it a list of your own words. |

*(There's also a "Large v3 Latest (**Best**)" in that list — same model, uncompressed, **3.1 GB**. It's a little more accurate and noticeably slower. Start with Compact; if Whisper wins the test and you want the last few percent, download Best afterward and re-run just that one.)*

Click each one and let it download. You can keep using your Mac while it works. Downloads happen once — after that everything runs offline.

**Note for later:** every time you switch models, the *first* dictation afterward takes a few extra seconds while the new model loads into memory. That's normal, and it's not part of what we're measuring. Do one throwaway sentence after every switch, then start the real test.

---

## Step 5 — The two settings that matter for your accent

While you're in **Settings**, find these:

### The Language picker

Three choices worth knowing:

- **Auto** — the engine guesses what language you're speaking. Convenient, but it can guess wrong mid-sentence, especially with an accent, and a wrong guess produces spectacular nonsense.
- **English** — forces English out. Usually the right choice if you're speaking English, accent or not, because it stops the engine from wandering.
- **Polish** — forces Polish out. Use this when you actually want Polish text.

We're going to test Auto against English rather than assume.

### Custom Vocabulary

**This box only appears when Whisper is your selected engine.** (Parakeet doesn't support it — the box will disappear when you switch to Parakeet. That's not a bug.)

This is the single most useful feature on this page. It lets you hand the engine a list of words to expect — and it's exactly what fixes the errors that annoy you most, because those are almost never ordinary English words. They're names, companies, products, and industry terms.

Put in one per line:
- Your own name and your family's names
- Your clients' and colleagues' names
- Your company name, your product names
- The jargon of your industry
- Any word you've already watched it get wrong

Write it the way it's **spelled**, not the way it sounds. Twenty to forty entries is plenty to start.

---

## Step 6 — The test (6 minutes)

Now we find out which engine actually hears you, instead of guessing.

**Where to do this:** Settings has a built-in test box that shows you the transcription without typing into a real document. Use that. If you can't find it, open TextEdit and make a blank document — just don't run this test inside anything that matters.

### The paragraph

Read **this exact paragraph** for every run. Same words every time — that's the entire point. If you change the words, you've got nothing to compare.

Read it at your normal speaking pace. Don't slow down, don't over-enunciate, don't "put on" an American accent. We want it to work on how you *actually* talk, not on a performance you'd never keep up.

> Thursday, the three of us went through the whole thing together. I thought the numbers were right, but the third sheet had a bug — the total was off by a bit, and I could not tell whether it was the bank feed or the way we had closed the month. We walked the vendor list, checked every invoice we had received, and found it: one payment had been booked twice. It took thirty minutes. Now the report is clean, the client is happy, and I would rather explain it in writing than say it out loud.

*(That paragraph isn't random. It's loaded with the exact sounds that shift most between Polish and English — the "th" in* through, third, whether*, the w/v pairs in* went, whole, vendor, invoice*, the hard endings on* bug, had, closed, booked*, and the short-vs-long vowels in* sheet, bit, feed, clean*. If an engine is going to stumble on your voice, it will stumble here.)*

### The runs

Do each one, then copy the result into the table below. **Remember the throwaway sentence after every settings change.**

| Run | Engine (Settings → Model) | Language | Custom Vocabulary |
|---|---|---|---|
| **A** | Parakeet v3 | Auto | *(not available)* |
| **B** | Parakeet v3 | English | *(not available)* |
| **C** | Whisper — Large v3 Latest (Compact) | English | leave empty |
| **D** | Whisper — Large v3 Latest (Compact) | English | **filled in** (Step 5) |

**Run E (optional but valuable):** pick whichever of A–D looked best, then throw away the script and just *talk* for sixty seconds about something real from your actual work — a client, a project, this week. Real speech is messier than reading aloud, and this is the run that tells you what daily use will actually feel like.

**If you plan to dictate in Polish too**, add these two, reading any Polish paragraph you like (same one both times):

| Run | Engine | Language |
|---|---|---|
| **F** | Parakeet v3 | Polish |
| **G** | Whisper — Large v3 Latest (Compact) | Polish |

### Scoring it

For each run, note three things:

1. **How many words came out wrong.** Count substituted, missing, and invented words. The paragraph is 97 words, so "5 wrong" means about 95% accurate. Don't count punctuation or capitalization — those are cosmetic and easy to fix.
2. **How fast it felt.** Instant / a short pause / annoyingly slow.
3. **Would you have had to fix it?** Could you have sent that text as-is, or would you be back in there editing?

That third one is the one that actually decides it. An engine that's 97% accurate but puts its mistakes in your clients' names is worse in practice than one that's 94% accurate and only fumbles filler words.

---

## Step 7 — Send this back

Fill this in and send it to Steve:

```
My Mac:        Apple Silicon  /  Intel        (circle one)
I mostly dictate in:   English  /  Polish  /  both

Run A  — Parakeet, Auto            wrong words: ___   speed: ___   would I edit it? ___
Run B  — Parakeet, English         wrong words: ___   speed: ___   would I edit it? ___
Run C  — Whisper, no vocabulary    wrong words: ___   speed: ___   would I edit it? ___
Run D  — Whisper, with vocabulary  wrong words: ___   speed: ___   would I edit it? ___
Run E  — free speech, best engine  how did it feel? ______________________________

The words it kept getting wrong:
  ______________________________________________________

Which one I'd want to live with:  ___
```

That last line is yours to decide. You're the only person who's heard all seven runs.

---

## When it stops working

Three problems cover nearly everything:

**Nothing happens when I press the key.**
Ninety percent of the time this is the permissions restart from Step 2. Quit VocaMac completely from the menu bar, relaunch it, try again. If you recently changed the hotkey, re-record it. If you use a Logitech mouse with custom button assignments, the mouse software sometimes quietly changes what it sends — just re-record the hotkey and it re-syncs.

**Text appears in some apps but not others.**
Some apps guard their text fields more aggressively than others. Note *which* app and tell Steve — it's a known category of problem with known fixes, not something you did wrong.

**It's transcribing, but it's nonsense.**
Almost always the Language picker set to Auto and guessing wrong. Set it explicitly to English (or Polish) and try again.

**For anything else**, there's a plain-text log at:

```
~/Library/Application Support/VocaMac/logs/vocamac.log
```

To open it: in Finder, press **Command-Shift-G**, paste that path, hit Return. Send the last page of it along with your question — it usually names the problem outright.

---

## One thing worth saying

You are not "fixing" your accent here, and nothing on this page is asking you to sound like someone else. You're picking a tool that works with the voice you have. Most people never do this test — they try whatever's in front of them, it mishears them a few times, and they conclude that dictation "doesn't work for people like me."

It works fine. It just needed six minutes and the right engine.
