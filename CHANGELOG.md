# Changelog

What changed in each Wonderarc release, newest first. Downloads and SHA-256 checksums are on the [Releases](https://github.com/wonderarc-dev/Wonderarc/releases) page.

## 0.1.39 (2026-12-13)

**A security update, and speaking a new agent into being now works.**

- **Security update:** the web framework under the app and the Mac app's runtime are updated. This closes several known vulnerabilities, two of them critical. Please update.
- **Speak it in, for real:** in **New agent**, say the name and what the agent should do, and Wonderarc fills in the fields in the background; no transcript in between. Dictation also no longer loses earlier words after a pause, in the dialog and in chat.
- **"Always allow", hardened:** an approval is bound to the exact app, the exact command and folder, and is checked again right before every click. Confirmations show where a rule is saved, stopping a task or revoking an approval takes effect immediately, and sessions in Git worktrees keep "Always".
- **A tighter Mac app:** local files no longer get extra rights inside the app.
- **Database hardening:** internal database functions are protected against a known lookup trick.

## 0.1.38 (2026-12-13)

**Set up agents by talking, and fewer interruptions.** Creating an agent is now one page you can fill in by voice, and "Always allow" finally means what it says.

- **New agent on one page:** name, description, how it runs, model and voice on the left, a live preview on the right. Or press **Speak it in**, say what the agent should do, and Wonderarc fills in the fields (macOS dictation). You can correct anything before you create it.
- **New agents can do everything from the start:** they read your whole Brain, including other agents' notes, and keep their own memory. Irreversible steps still ask first. You can change all of this later in the agent's settings.
- **"Always allow" covers the whole app:** allowing clicks in an app now applies to clicking anywhere in that app, not just one spot. Buttons Wonderarc recognizes as send, delete or pay, and password fields, still ask every time. A permanent approval is confirmed once in a macOS dialog and can be revoked under Settings → Agents on your Mac.
- **No more title bar:** the window's top bar is gone in every view. Content reaches the top, and you can still move the window by its top edge.
- **Plainer model choice:** you see the model names and the provider's prices, without extra brand names in between.

## 0.1.37 (2026-12-13)

**Calmer, faster and steerable.** The biggest update since the rename: you can talk to agents while they work, answers stop jumping, and your Claude and Codex subscriptions last longer.

- **Steer agents while they work:** write to Codex during a run and it picks up your message at the next step instead of after it is done. `Enter` queues, `⌘↩` steers now; choose the default in Settings.
- **Plan under the last message:** for longer tasks the agent's own plan ("Plan 2/5") shows below its latest message and disappears when it is done; move it into a widget to keep it in view.
- **One-click handover:** when Claude Code or Codex hits its limit, continue the same session with the other one in the same repo, with a handover note.
- **Calmer chat:** replies no longer change width or jump while they stream, and long answers stay complete.
- **Lighter on your subscriptions:** Codex continues its thread per chat (better caching), screenshots are smaller, tool lists are about 40 % shorter, and repeated identical tool calls are stopped.
- **New sidebar and window frame:** icons only with labels on hover, a cleaner title area without the bubble around the window buttons, full-screen aware, and a smooth glass wipe when switching tabs.
- **Zentrale:** a "Today" tile with one tap per suggestion, compact widgets that size to their content, a calmer morning briefing, a calendar agenda across all your calendars, tiles you can resize from every edge, and file import progress right in the Zentrale.
- **Sessions:** a proper full view and a tidier detail panel.
- **Settings:** a clearer order, usage split by Claude, Codex and Wonderarc, shorter texts, and the Friends page loads reliably again.
- **Upgrade:** one button opens all plans in a pop-up.
- **Wonder Talk:** voice stays included in your weekly allowance, including the agent's thinking during a call; when something is blocked you see the actual reason.
- **Brain:** finds short keywords and dates more reliably, searches inside file contents from the file tree, renders Markdown cleanly, and "Replaced" shows only recent changes.
- **Notifications that arrive:** "Session waiting" is on by default, a forecast tells you how long your subscription will last at the current pace, a quiet card appears before meetings, and result banners are capped at three a day.
- **Fixes:** a queued message could go to the wrong chat or repeat; renaming a Brain item could overwrite another item's text; prices no longer mention VAT (small business); downloads are now named Wonderarc.dmg.

## 0.1.36 (2026-12-10)

**Loop is now Wonderarc.** Same app, new name: your account, chats, Brain and settings carry over unchanged.

- New name and look everywhere: app, emails and website ([wonderarc.dev](https://wonderarc.dev)).
- Your chosen subscription model (Codex, Claude) now stays selected after a restart.
- Wonder Talk: change the voice directly in the model menu; the agent keeps it.
- Brain: share with friends straight from "Share"; the trash moved next to "New file / New folder"; less clutter in the sidebar.
- Purchase confirmations now include the full contract terms; yearly plans can be cancelled monthly after the first year.

## 0.1.35 (2026-12-07)

Also contains the changes of 0.1.34, which was not published on its own.

- Early warning when a Claude or Codex subscription reaches 80 % of its limit: a hint in the bar and at most one Mac notification per limit window, respecting quiet hours.
- Learned approvals: if you keep allowing the same action, Wonderarc suggests allowing it permanently, once. You can see and revoke learned approvals in a list.
- Optional second check: a result can be reviewed with your other subscription before it is marked as done (off, only for actions with an effect outside your Mac, or always).
- "What your agents did": an activity log of the last 7 days, exportable as CSV.
- Daily wrap-up on weekdays and a weekly review on Fridays, each as one notification.
- Thumbs up or down on proactive cards; your feedback shapes the next morning briefing.
- For each trigger you choose whether the agent asks, suggests or acts on its own.
- Role templates (research, draft, reviewer) when you create an agent.
- The approval dialog shows the expected cost range and how a task will be run.
- "Chat finished" notifications respect quiet hours and "important only".
- New accounts pick a model for their first agent during setup; chats no longer fall back to a default model without asking.
- Sessions that hit a limit now appear under "Done" instead of "Needs you", and sessions you read stay read after switching accounts.
- You can cancel your subscription from a page that works without signing in.

## 0.1.33 (2026-12-05)

- The Sessions tab shows which account each session runs on.
- Each chat remembers its model and reasoning level.

## 0.1.32 (2026-12-05)

Also contains the changes of 0.1.31, which was not published on its own.

- Send messages to Claude Code and Codex sessions on your Mac from Wonderarc.
- Every task gets an ID, so you can follow it across agents.
- Dictation: better punctuation and vocabulary, plus pause and send.
- Quieter folder sync.

## 0.1.30 (2026-12-04)

- Dictation in the Mac app now uses Apple's speech recognition.
- Simpler dictation: one button to start, and the bubble only shows the answer.

## 0.1.29 (2026-12-04)

- Claude Code and Codex can read Brain files stored on your Mac through the Wonderarc connector.

## 0.1.28 (2026-12-04)

- New chat bubble style "Light edge", with a switch under Appearance.
- Security hardening and stability fixes.

## 0.1.27 (2026-12-01)

- Chat answers appear while they are being written.
- Faster and more reliable Brain search.
- More reliable notifications, morning briefing and purchases.
- Better protection of secrets and many smaller fixes.

## 0.1.26 (2026-11-29)

- A broad round of fixes across billing, voice, sessions, computer use, chat, setup, calendar and Brain search.
- Each view has its own tab color.

## 0.1.25 (2026-11-29)

- Smoother setup for new accounts.
- Spending limits.
- A looser permission level now always needs a confirmation from macOS first.
- Slimmer call bar; subagents appear when you expand a session.
- Voice improvements and a refined window frame.

## 0.1.24 (2026-11-28)

- A short tour for each tab.
- Purchase and security fixes.

## 0.1.23 (2026-11-27)

- Bring other agents into a chat or a voice call.
- Agent World shows a figure for each session.
- Results open large, with formatting.
- Better turn-taking in voice calls with several agents.

## 0.1.22 (2026-11-27)

- New notifications appear briefly at the top of the screen. The full history is behind the bell.
- A button in Sessions takes you straight to Agent World.
- Your main agent remembers earlier decisions and uses them in new answers.
- Noticeably faster answers.
- Watchers work more reliably and explain errors more clearly.
- More security: secrets are better protected, and other processes only get what they need.

## 0.1.21 (2026-11-26)

- Freeforms: a website widget that can trigger an agent, and saved layouts (presets).
- Smaller model slider.
- Cancel your subscription online at any time.

## 0.1.20 (2026-11-26)

- A compact limit indicator.
- Faster Brain.
- Computer use needs fewer rounds.
- Improved model picker.

## 0.1.19 (2026-11-26)

- The limit notice can now be dismissed for good.

## 0.1.18 (2026-11-26)

- Widgets: "Needs you" in one place and a Sessions widget.
- Smoother transitions and a new Agents header.
- Limit notice and "Open in Claude".
- Your main agent can steer your sessions.
- Tidier settings.

## 0.1.17 (2026-11-26)

- Agents tab rebuilt.
- Each agent has its own voice.
- Sessions keep running in the background; a "finished" notice with a progress bar.
- A switch for proactive suggestions.

## 0.1.16 (2026-11-25)

- Mac tasks: an agent can propose a task for your Mac, and you approve it under "Needs you".
- Scheduled and background runs also work for accounts without their own server.
- Usage of runs that could not be measured is now billed correctly.

## 0.1.15 (2026-11-25)

- Add your own server over SSH, test the connection, open it in Terminal and run agents on it. Private keys never leave your Mac.
- A background runner on your server: a routine can run "Mac, otherwise server", and the server takes over when the Mac is off.
- Menu bar mode: closing the window keeps the app running. Quitting asks first if work is still running.
- A "While you were away" card after longer absences.
- Push notifications to your phone for questions from your agents.
- Templates for proactive work: morning briefing, calendar triggers, Apple Mail triggers, Slack and GitHub triggers.
- New agent figures with a status light.
- Weekly dictation limit with a clear message that shows the remaining time.
- The interface mirrors correctly for right-to-left languages.
- Further hardening of sign-in, input limits and the local server.

## 0.1.14 (2026-11-24)

- Agents tab rebuilt: sessions grouped as "Needs you", "Running", "Newly finished" and "Done". "Open" jumps to the right app.
- Your main agent and voice calls know the state of your Claude and Codex sessions and report when a session and all its subagents are finished.
- Home card "Who needs you?" and the shortcut Cmd+Shift+E.
- Calls: you can finish speaking, follow-up requests are noted, and agents can answer each other.
- Clear messages when macOS permissions are missing, with a button to the right setting.
- Several features that looked finished but did nothing now work, among them "Exclude sensitive pages", clearing the Brain and dismissing notifications.
- Timeouts and clear errors on slow networks during sign-in and checkout.

## 0.1.13 (2026-11-22)

- Stricter sign-in checks and input limits.

## 0.1.12 (2026-11-22)

- Sign-in with a 6-digit email code.
- Security fixes for permission handling and for how credentials are passed to helper processes.

## 0.1.11 (2026-11-22)

- Update card, email triggers, Drive folders and a Help menu.
- Several fixes for reading and indexing files.

## 0.1.10 (2026-11-22)

- One-time cards on the home screen, a tour without overlaps and a darker call bar.

## 0.1.9 (2026-11-22)

- Returning from the browser after sign-in works reliably.

## 0.1.8 (2026-11-21)

- Read mail from Gmail and other accounts through Apple Mail on your Mac.
- Google sign-in asks only for name and email.
- Email setup needs no manual steps.
- Fixed a dead end in the sign-in flow.

## 0.1.7 (2026-11-21)

- New sign-in, a developer demo and a Brain setup scanner.

## 0.1.6 (2026-11-21)

- New onboarding, a short tour for each area and yearly prices.

## 0.1.5 (2026-11-21)

- Direct purchase, and voice paid from your balance.

## 0.1.4 (2026-11-21)

- The app connects through a new server address.

## 0.1.3 (2026-11-20)

- Agent World: name plates only appear on hover.

## 0.1.2 (2026-11-19)

- Session overview, a new session card and an update notice.
- Fixed the session agent after switching accounts.

## 0.1.1 (2026-11-19)

- First release delivered through GitHub Releases, with automatic updates.

## 0.1.0 (2026-11-19)

- First build for testers.
