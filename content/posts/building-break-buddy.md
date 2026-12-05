---
title: "Building Break Buddy: A Break Reminder That Waits Until Your Meeting Ends"
date: 2026-12-04T20:40:00-08:00
draft: false
tags: ["swift", "macos", "claude-code", "side-project"]
categories: "projects"
cover:
  image: "/images/covers/building-break-buddy.jpg"
  alt: "Break Buddy's full-screen eye break prompt with a countdown ring and Start, Snooze and Skip buttons"
---

Working with AI agents quietly removed all the natural stopping points from my day. There's always something mid-flight: an agent editing files, a test run to watch, a diff to review, one more prompt to send. So there's never an obvious moment to look away from the screen, let alone go outside and touch grass. The rest of the day is meetings, often back to back.

Break reminders should help, but most are dumb about both. The eye break fires in the middle of a call while I'm sharing my screen, I swat it away, and the break never happens. Meanwhile my agents keep the Mac busy while I'm off getting water, so the timer thinks I've been working the whole time.

So I built [Break Buddy](https://github.com/mikedelgaudio/break-buddy): a macOS menu bar app that knows when I'm in a meeting, and knows the difference between _me_ working and my agents working.

## What makes it cool

**It waits until your meeting ends.** Breaks that come due during a call are held, then offered as _one_ catch-up break about a minute after the call ends. A two-hour meeting doesn't leave a backlog of six reminders, and back-to-back calls stay quiet until the first real gap. It detects calls by asking Core Audio which apps have the microphone open, and whether any camera is on. That's per app, with no permission prompt and no recording. The menu tells you exactly what it saw: `Deferred · Microsoft Teams using microphone`.

{{< figure src="/images/posts/break-buddy/catch-up.jpg" alt="Full-screen catch-up prompt reading Your meeting is over, with a Start 2-minute break button" caption="After a call, one catch-up break covers everything you missed. It waits for your click." >}}

**It counts you, not your agents.** macOS keeps a separate idle clock for the physical keyboard, mouse and trackpad, and agents never touch it. Three minutes without _your_ input means you stepped away, and that time counts as a break. A video playing (Chrome's "Video Wake Lock") counts as watching, not away. Locking your Mac means you walked away, so the timers reset.

**Breaks are hard to miss but easy to escape.** A full-screen countdown on every display, with Start, Snooze and Skip, an "I already did it" link, and Esc always gets you out. Eye and movement breaks can each be turned off.

{{< figure src="/images/posts/break-buddy/countdown.jpg" alt="Eye break countdown ring showing 0:12 remaining" caption="The countdown. Look at something far away until the ring runs out." >}}

{{< figure src="/images/posts/break-buddy/done.jpg" alt="Break complete screen with a checkmark reading Nice break" caption="Done. The eye timer restarts." >}}

{{< figure src="/images/posts/break-buddy/settings-breaks.jpg" alt="Break Buddy settings with switches for eye and movement breaks and preset buttons" caption="Settings: each break type has its own switch, and every option is one click." >}}

## How I built it with my tools

I didn't open Xcode once. I wrote a one-page brief of the behavior I wanted (the meeting rules, the edge cases, what "done" looks like) and built it with [Claude Code](https://claude.com/claude-code), milestone by milestone: timers and catch-up first, then sleep and lock handling, then meeting detection. My job was the product calls. The menu bar countdown jitters. The settings window is too narrow. Locking should reset everything. The icon looks like it's watching me.

The part that made this work was **verification, not code generation**:

- **End-to-end tests against the real app.** The app has a test mode with a clock that only moves when told. Sixty scenarios, like "Teams opens the mic for 40 minutes, then a new call starts during the grace period," run against the actual app in about 30 seconds. They caught real bugs, like a catch-up that got swallowed if you walked away right after a reminder.
- **Probing reality.** Claude Code added a `probe --watch` mode, and I ran it during a real Google Meet call. That's how we learned muting doesn't stop mic input, so mute never ends a meeting by accident.
- **Codex for the icon.** The first icon, a wide-open eye, felt like surveillance. I asked Codex for calmer concepts, and the resting eyes won.
- **Shipping on autopilot.** Every push to `main` runs the suite on a GitHub Actions macOS runner and, only if it passes, publishes a release and updates my Homebrew tap.

![Icon candidates generated with Codex: the original eye, a coffee cup, resting eyes, a sunrise and an armchair](/images/posts/break-buddy/icon-options.jpg)

## Try it

Install instructions and the source are on [GitHub](https://github.com/mikedelgaudio/break-buddy).

The agents will still be working when you get back. Go touch some grass.
