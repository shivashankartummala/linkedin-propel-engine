# 🚀 LinkedIn Propel Engine (Muse Copilot Edition)

> **Zero-Risk, 1-Reply Mutual Engagement Copilot for Creators & Leaders**

LinkedIn Propel Engine is an autonomous engagement skill built for a private circle of 15–20 active LinkedIn creators running inside **Metamuse**.

Instead of unpredictable auto-bots, Propel Engine implements a **Human-in-the-Loop 1-Reply Approval Model**:
1. Muse monitors your pod members' latest posts using its authenticated browser session.
2. Muse crafts **3 razor-sharp 12–20 word comment options** (strictly zero emojis, zero generic praise) and likes the post while sweeping — only if it isn't already liked (it checks first, since clicking a liked post would unlike it).
3. Muse delivers the options directly into your chat.
4. Each card arrives as its own chat message with **tappable `POST 1` / `POST 2` / `POST 3` buttons directly beneath it** — tap one to approve (or reply `POST 1` in text, or type a custom edit). One option per card is marked ⭐ **Recommended** — the pick that best fits the post, the author, and your stance (anti-hype, realist, humanist). After the final wave, a **Post all recommended** button posts every card's recommended comment at once, and a second **Post selected + recommended for the rest** button (no number — the count would mislead, since part of the batch is your picks) posts your own picks where you tapped them and the recommended for the rest.
5. Muse executes the browser submission using a **strict human-mimicking DOM protocol** (natural dwell time, reading scroll, keystroke jitter, and proofreading pauses), then likes your own comment once it is verified live.

---

## ⚡ The 1-Reply Engagement Loop

```
1. Muse detects fresh post from pod member (<24h)
2. Muse sends a card with 3 comment options + tappable buttons beneath it
3. You tap "POST 1" (or reply in text)
4. Muse opens browser, simulates reading delay, types with keystroke jitter, and submits!
```

---

## 💬 How to Invoke

Everything runs from plain chat messages — no CLI, nothing to configure after setup:

| Say this | What happens |
|---|---|
| `run propel sweep` | **Pod Mode** — Muse scans all pod members for posts from the last 24 hours and sends one POD ALERT card per fresh post. |
| `run self sweep` | **Self Mode** — Muse scans your own posts from the last 3 days for comments you haven't replied to and sends one REPLY ALERT card per unanswered comment. |
| Tap `POST 1` / `POST 2` / `POST 3` under a card | Approves that exact comment (or reply) and posts it via the browser with human pacing. |
| Tap `Post all recommended` after the final wave | Posts every card's recommended comment in this sweep at once, with the usual pre-post checks; any comment that fails a check is held and reported, not posted. |
| Tap `Post selected + recommended for the rest` after the final wave | Posts each card's explicitly picked option where you tapped one, and the recommended option for every other card in this sweep, with the usual pre-post checks; no number is shown on the button, since the batch mixes your picks with the recommended for the rest. Any comment that fails a check is held and reported, not posted. |

**Hook-match gate (added 2026-12-10):** before posting, the live post's first lines are compared against the hook recorded on the card. If the post is materially about something else than the hook the options were drafted against, that card is held, its options are voided, and a corrected card is surfaced for a fresh tap — the rest of the batch still posts. Sweep hooks are recorded as verbatim quotes of the post's first 1–2 lines so this check has something solid to compare.
| `Lee: POST 2` (typed) | The same approval in text form — creator name + option number. Sending your own edited comment text works too. |
| `done` or `skip rest` | Ends the current queue; untapped options are dropped. |
| `add <profile URL or name> to the pod` | Adds a creator to `members.json` (name matches are confirmed with you before saving). |
| `remove <name> from the pod` | Removes a creator from `members.json`. |
| `stop author comments` | Turns off the automatic author's comment on your series posts. `start author comments` turns it back on. |

First run with an empty `members.json`? Just say `run propel sweep` — Muse runs the guided setup first (your own profile URL + your pod list), then sweeps.

---

## 💬 Approvals on WhatsApp (added 2026-11-20)

Prefer approving from your phone? Link Muse to WhatsApp in the Muse app and all sweep cards, reply cards, and series drafts arrive in a one-to-one WhatsApp chat with Muse instead of the main chat. Tap the POST buttons where they render, or just type `POST 1` / `POST 2` / `POST 3` — typed approvals work the same as here. Posting still waits for the final wave and still needs your explicit approval of the exact text. Each friend who sets this up from the repo links their own Muse to their own WhatsApp.

---

## 🪞 Self Mode: Never Miss a Comment on Your Own Posts

Run **`run self sweep`** and Muse flips the lens:

1. Muse scans **your own posts from the last 3 days** for comments you haven't replied to yet.
2. For each unanswered comment, you get a **REPLY ALERT** card showing the commenter, their full comment, and **3 reply options** (12–20 words, same strict rules) from three reply angles:
   - **1️⃣ Adds Depth**: A concrete detail, a number, or the reasoning behind your post.
   - **2️⃣ Dry Wit**: A light, dry-humored acknowledgment in your voice — warm, never flattery.
   - **3️⃣ Socratic Follow-up**: A question back to the commenter that keeps the thread alive.
3. Tap the button beneath the card and Muse posts the reply **nested under that exact comment**, using the same human-mimicking protocol.

Comments you wrote yourself and threads you already answered are skipped automatically.

**Author's comment (added 2026-12-11):** if you publish a daily series, self sweeps also check your series posts from the last 24 hours. A series post with no top-level comment from you gets a fixed author's comment posted automatically — one pre-approved template for question days, one for breakdown days — with the usual thread check in both sorts, human pacing, verified live, your comment liked, and reported in the sweep summary. If you already commented top-level, manually or otherwise, it's skipped. This is the one standing exception to tap-to-approve: the template texts are approved once, up front. Say `stop author comments` to turn it off, or ask Muse to change the template wording.

---

## 🤖 The Human-Mimicking Browser Protocol

When you approve a comment via chat, Muse executes with strict anti-bot protections:
1. **Dwell & Reading Simulation**: Pauses 15–25 seconds after page load with natural vertical scrolling to simulate reading.
2. **Focus Delay**: Clicks comment box and pauses 2–3 seconds before typing.
3. **Keystroke Jitter**: Types character by character with 25–50ms delays and natural micro-pauses between words (no instant string injection).
4. **Proofreading Pause**: Waits 3–5 seconds after typing before moving to the submit button.
5. **Post Verification**: Waits 4–6 seconds after clicking submit to confirm the comment rendered in the feed.
6. **Inter-profile delay**: Waits 20 seconds between visiting one profile and the next in a sweep, and 20 seconds between posts in self sweeps. Every action inside a profile — harvesting and posting queued comments alike — runs at strict human pacing.

---

## 🛠 Setup in Metamuse (30 Seconds)

1. **Import this repository** into your Metamuse agent:
   `https://github.com/shivashankartummala/linkedin-propel-engine`
2. **Prerequisite: One-Time Interactive Login**:
   - The first time Muse runs this skill (or if your session ever expires), Muse will automatically launch an interactive browser session at `https://www.linkedin.com/login` and hand control over to you.
   - Simply take over the browser window, log in with your credentials, verify your home feed loads, and hand control back to Muse.
   - Muse saves this persistent session permanently and immediately proceeds with the sweep!
3. **Pod roster (`members.json`)**:
   - On first run you don't need to edit anything by hand — Muse walks you through it: it asks for your own LinkedIn profile URL, then collects the creators you want in your pod (URLs or names; name matches are confirmed with you before saving) and writes `members.json` for you.
   - Anytime after that, just say "add <profile> to the pod" or "remove <name> from the pod" in chat, or edit `members.json` directly: set `"my_profile_url"` to your own profile URL (so Muse never comments on your own posts) and keep pod members in the `"members"` array (up to 20).
4. **Choose where cards land** — Muse asks during first-run setup: keep sweep cards in this chat, or deliver them to WhatsApp? If you pick WhatsApp, connect it in the Muse app and Muse points the scheduled sweeps (and the series drafter, if you want) at the WhatsApp chat. Either choice works, and you can switch later just by asking.

---

## 🔄 Upgrading (existing users)

Already set up? Upgrading never touches your setup. An update only replaces two files — `SKILL.md` and `README.md`. Your `members.json` roster, your wave schedule, and your delivery choice (Muse chat or WhatsApp) stay exactly as they are. No re-setup, nothing posts during an upgrade, and the approval gate doesn't change.

**The one-line way** — say this to your Muse:

> Update my LinkedIn Propel Engine skill from https://github.com/shivashankartummala/linkedin-propel-engine — replace SKILL.md and README.md from the comment-bot folder, keep my members.json.

Your Muse pulls the latest files, swaps them in, and confirms. Because every scheduled wave reads `SKILL.md` first, the new rules apply from your very next sweep — no restart needed.

**The manual way** — download `comment-bot/SKILL.md` and `comment-bot/README.md` from the repo and drop them into your skill folder, replacing the old copies. Do not touch `members.json`.

**Am I current?** Compare the **Last updated** date at the top of your `SKILL.md` with the one in the repo's `comment-bot/SKILL.md`. Same date = you're on the latest build.

Two ground rules:

- Upgrade between sweeps, not mid-wave, so a running sweep doesn't read a half-swapped file.
- If a release ever changes the schedule itself (wave times, roster split) or adds a setup choice, the announcement will say so — a file swap alone won't apply that part; ask your Muse to apply it too.

---

## 🛡️ Strict Commenting Rules (Enforced by Muse)

- **Strictly Zero Emojis**: Absolutely no emojis (no rockets, smileys, thumbs up, etc.) inside the comments. Clean, pure professional prose only.
- **Length**: Strictly 12 to 20 words per comment.
- **Zero Generic Praise**: Never uses "Great post", "Kudos", "Totally agree", "Spot on", or "Well said".
- **Zero Parentheses**: Never includes `(` or `)`.
- **Three Strategic Angles**:
  - **1️⃣ Pragmatic Architecture**: Production trade-offs and operational realities.
  - **2️⃣ Contrarian Realist**: Grounded perspective puncturing corporate/AI hype.
  - **3️⃣ Socratic Question**: Thoughtful question prompting the author to reply.

---

## 📋 Operational Notes (learned in production)

- **One comment per post, one reply per comment — across all days.** Before surfacing a card, Muse checks every prior day's sweep file and the already-commented list, and re-checks the live thread in both "Most relevant" and "Most recent" sorts before posting. A post you already commented on is never re-surfaced.
- **Sign-in walls are usually throttling, not a logout.** If a wall flashes mid-sweep or mid-post, Muse waits 30–60 seconds on the page, goes back to the feed, and restarts from where it left off. Only if that fails does it ask you to sign in — with Google ("Continue with Google"), never a username/password form.
- **State file:** each day's sweep is recorded in `sweeps/YYYY-MM-DD.json`, and every surfaced entry carries its 3 drafted options, so nothing is lost if a chat report gets summarized.
- **Likes (added 2026-12-03):** every surfaced post gets liked during the sweep, and every posted comment gets liked after it verifies live. Both check the button state first and click at most once — a second click would remove the like. Each state-file entry records `liked` and `own_comment_liked`.
- **Large threads:** posts with 100+ comments that can't be fully verified are held with no card until a full thread check is possible.
- **"Post not found" is not proof of deletion (learned 2026-12-04):** activity-form links (`urn:li:activity:<id>`) can return "Post not found" while the post is live — one batch wrongly reported 6 posts deleted, and all 6 were live when reopened in share form (`urn:li:share:<id>`, same numeric ID). Posting tasks prefer share-form URLs and, on a "Post not found", retry the share form, then the author's Activity list / exact-phrase search, before holding a comment as deleted.
- **Micro-batch waves (added 2026-11-19):** every scheduled sweep runs in 3 sequential waves, 15 minutes apart, one LinkedIn session at a time — never parallel. Pod waves (A: Madhan, Sravan, Lee, Rajendra, Sridhar, Krishna; B: Gaurav, Vamsi, Robin, Narendra, Dharani, Aurobinda; C: Murali, Charan, Praveen, Harish, Akash Shinde, Michał Marczuk — rebalanced 6/6/6 on 2026-12-03 at Siva's approval; Prem shankar removed and Michał Marczuk added 2026-12-04); self waves cover your posts by recency (newest 4, next 4, rest). Each wave's cards land as soon as that wave finishes. Taps on early-wave cards queue up and post only after the final wave reports the sweep complete. One option per card is marked ⭐ Recommended (the pick that best fits the post, the author, and your stance — anti-hype, realist, humanist); after the final wave, a Post all recommended button posts every card's recommended comment at once, and a Post selected + recommended for the rest button (no number on it) posts your picks where you tapped them and the recommended for the rest. Pod morning 06:00/06:15/06:30, pod midday 11:30/11:45/12:00, pod evening 19:30/19:45/20:00; self early 05:00, morning 07:00, midday 10:30, afternoon 12:30, evening 16:30, each followed by waves at +15 and +30 minutes.
- **WhatsApp delivery (added 2026-11-20):** all 24 wave crons and the daily series drafter deliver to the WhatsApp side chat once it is linked; move delivery by setting each job's delivery chat to the WhatsApp chat ID and rewording "main chat" in the job bodies to "WhatsApp chat". Approvals work by tap or by typing `POST 1/2/3`.

## 📋 Example Chat Interaction

```markdown
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📢 POD ALERT: MADHAN VADLAMUDI (Today)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 Post Hook / Topic:
"Breaking down monolithic architectures too early creates network overhead..."

🔗 [👉 View Post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7251...)

💡 Proposed Comment Options (12–20 Words | No Emojis):

1️⃣ Pragmatic Architecture [18 words]
Solid operational point here. Scaling this in production always comes down to disciplined team execution and clear ownership.

2️⃣ Contrarian Realist [18 words] ⭐ Recommended
The real bottleneck was never raw execution speed - it has always been reviewing and maintaining untrusted diffs.

3️⃣ Socratic Question [16 words]
How is your team handling boundary validation when unexpected edge cases hit production under peak traffic?

⭐ Recommended: POST 2 — the grounded counter to the hype, in your voice.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
👉 How to Publish:  
• Tap the 'POST 1', 'POST 2', or 'POST 3' button directly below this card and I will submit it via browser!  
• Or reply 'POST 1', 'POST 2', or 'POST 3' (or type a custom edit).
• Or tap Post all recommended after the final wave to post every card's recommended comment at once, or Post selected + recommended for the rest to post your picks plus the recommended for the rest.
```

When you reply **`POST 1`**, Muse replies:
> ✅ **Successfully published to Madhan Vadlamudi's post!**  
> 💬 *"Solid operational point here. Scaling this in production always comes down to disciplined team execution and clear ownership."*  
> 🔗 [Open Post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7251...)
