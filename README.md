<div align="center">

<img src="docs/brand/icon.png" alt="Project Cassandra" width="120">

# Project Cassandra

### Your second brain, alive. On your own Mac.

A personal AI companion that works your Mac, remembers what matters, and answers out loud.<br>
Private and local at heart: her memory already lives on your Mac, and her thinking is moving there next.

![Voice: on your Mac](https://img.shields.io/badge/voice-on%20your%20Mac-3B5BDB)
![Memory: on your Mac](https://img.shields.io/badge/memory-on%20your%20Mac-3B5BDB)
![Thinking: moving to your Mac](https://img.shields.io/badge/thinking-moving%20to%20your%20Mac-F2C48A)
![Status: in development](https://img.shields.io/badge/status-in%20development-555555)

<img src="docs/screenshots/hero.webp" alt="A flight into a galaxy of memories: one lights up with its links, then everything falls into Cassandra, a glowing orb, and bursts apart into the galaxy again" width="100%">

[Watch the film](#watch-the-film) &nbsp;·&nbsp; [What she can do](#what-she-can-do) &nbsp;·&nbsp; [Private and local](#private-and-local) &nbsp;·&nbsp; [A closer look](#a-closer-look) &nbsp;·&nbsp; [Where it stands](#where-it-stands) &nbsp;·&nbsp; [Questions](#questions)

</div>

> [!NOTE]
> **In development and closed source.** This page shows what Cassandra is and where she is going. The app is not released yet.

Cassandra (Cassie for short) lives in your menu bar. Say her name, or double-tap and hold the right ⌘ key, and talk. She answers out loud, and she remembers: the race you signed up for, who you are running it with, and how you like your answers.

## Watch the film

https://github.com/user-attachments/assets/1961ead3-7fbc-43be-9f47-9f454f4fbe38

<div align="center"><sub>Sound on. The galaxy, the deck and her voice are the real thing. The Mac windows around them are drawn for the film.</sub></div>

## What she can do

<div align="center">

<img src="docs/screenshots/does.jpg" alt="Four things said to Cassandra: a message rewritten to be friendlier, a dinner added to the calendar, a ring drawn around the Export button, and a card asking before 14 files go to the Trash" width="100%">

</div>

**Talk like a person.** Call her, interrupt her, change the subject. If you cut her off, she remembers what she had not said yet, and finishes only if it still matters.

**Remember.** Tell her something once. She keeps it as a small file you can read, edit or delete, and finds it later even when you use other words. "When is my sister's birthday?" finds the note that says "Mia, my sibling, was born on 4 May".

**Learn how you like things.** "Keep your answers short" is enough. You can see everything she has learned about you, and undo it.

**Work your Mac.** Open apps, arrange windows, play music, read a web page, add a calendar event, set a timer or a reminder. Simple commands such as "open Notes" or "Chrome on the left" run at once, without any AI model.

**Repeat your routines.** "When I say work mode, open Mail and Notes" teaches her a phrase. "Every weekday at 9, tell me my day" runs on its own.

**Help with what is on screen.** Select some text and say "make this friendlier". Ask "where do I click?" and she marks the spot.

### Safe by default

- **She asks first.** Sending, deleting, buying, changing files and any command she does not know to be harmless wait for your yes on a card. No answer means no.
- **She does not pretend.** A reply that claims something was done is checked against what really happened before she says it.
- **Some things she never does**, such as erasing a disk or running as administrator.
- **She does not keep** passwords, card numbers or other sensitive details about you in what she learns.

### Talking to her

| You want to | Say or do |
|---|---|
| Start | "Cassandra" or "Cassie", or double-tap and hold the right ⌘ key |
| Interrupt | Just talk over her |
| Stop | "That's all", "goodbye", or press `Esc` |
| See your memory | "Show me your dashboard" |
| Change the subject | "New chat", or "switch to the one about the trip" |

## Private and local

Most assistants live on someone else's computer. The things you would tell a second brain, such as who matters to you, what you plan and what you forget, are the things that should not have to leave yours.

That is the idea Cassandra is built around, and most of it already works that way:

| | Where it happens | |
|---|---|---|
| **Hearing her name** | On your Mac | ✅ |
| **Turning your speech into text** | On your Mac, with whisper.cpp | ✅ |
| **Her voice** | On your Mac, with Kokoro | ✅ |
| **Your memories** | Plain files on your Mac, one per memory | ✅ |
| **Finding a memory by meaning** | On your Mac, with a small model | ✅ |
| **Backups** | A daily copy in a folder you choose | ✅ |
| **Thinking of the answer** | The AI model you choose, usually in the cloud | 🟡 next |

**The honest part.** Today, when she thinks with a cloud model, that model receives your words, the titles of your notes, the notes and facts she uses for the answer, and a little context such as your next calendar events. Your recorded voice and the full text of your other notes stay on your Mac. If you ask her to search the web or play a song, those requests go online too.

**Where it is going.** Her thinking is moving onto your Mac too, so that a question, the memory behind it and the answer never have to leave the room. She can already be switched to a local model through Ollama, as an early option. Making a local model good enough to be her everyday mind is the main goal of the project.

## A closer look

<div align="center">

**Your memory, as a galaxy**

<img src="docs/screenshots/galaxy.jpg" alt="The dashboard: 200 memories drawn as glowing neurons around Cassandra, who sleeps as a light in the middle" width="100%">

<sub>Every light is one memory. Cassandra sleeps in the middle. The nearer a memory is to her, the more recently it changed.</sub>

<br><br>

**Ask, and the memories come out of her**

<img src="docs/screenshots/answer.jpg" alt="Cassandra as an orb, with the memories 'Anna' and 'Lisbon half marathon' coming out of her next to her answer about the race" width="100%">

<sub>You see which memories an answer came from.</sub>

<br><br>

**Open any of them**

<img src="docs/screenshots/memory.jpg" alt="The memory 'Health and fitness' selected in the galaxy, its links lit up and a card listing related memories" width="100%">

<sub>Its links light up. Read it, follow it, change it.</sub>

<br><br>

**The Cassie deck**

<img src="docs/screenshots/deck.jpg" alt="The Cassie deck in four states: listening, thinking, speaking, and asking permission before moving files to the Trash" width="100%">

<sub>A small card at the top right of your screen, whatever you are working in.</sub>

<br><br>

**An old iPhone as her display**

<img src="docs/screenshots/hub.jpg" alt="The Cassie hub on an iPhone, at rest with the time and Mac gauges, and while she speaks with her reply as a caption" width="100%">

<sub>Optional. It only shows; it does not listen, and it never receives your memories.</sub>

<br>

<sub>Everything on this page was made with invented notes, people and numbers.</sub>

</div>

## Where it stands

| | |
|---|---|
| **In daily use** | Voice, the deck, memory, the galaxy, the iPhone display |
| **Built, being tested on a real Mac** | Working other apps, windows, music and calendar; the newest looks and speed-ups shown here |
| **Next** | A local model as her everyday mind; an encrypted backup outside your Mac |

## Questions

**Can I install it?**
Not yet. It is in development and closed source. Star or watch this repo to hear when that changes.

**Does it work without the internet?**
Partly. Listening, speaking, your memories and simple commands do not need it. Her thinking does, unless you switch to a local model.

**Is anything sent to the makers of Cassandra?**
No. There is no Cassandra account and no Cassandra server. With a cloud model, she talks directly to that provider with your own key.

**What do I need?**
A Mac with a microphone. Until local thinking is ready, also your own account with an AI provider. The iPhone is optional.

**Is the galaxy just for show?**
It is your real memory, drawn. The drifting dust and the travelling lights are decoration; every glowing neuron is something she remembers.

<br>

<div align="center">

**Private by design. Yours to keep.**

<sub>Developed by Chetan Singh</sub>

</div>
