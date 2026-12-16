# StepBreaker（小步拆解器）

Turn "I don't know where to start" into five small steps you can do today.

StepBreaker takes one task you're stuck on and breaks it into exactly five
small steps. Every step comes with:

- **Done looks like…** — a concrete finish line, so you know when a step is
  actually complete.
- **Stop here if…** — a safe stopping point for when you get stuck, so
  stopping is a plan, not a failure.

Steps that touch passwords, payments, deletion, or logins are automatically
flagged **"Stop and confirm first"**, with a reminder to use only official
flows and never share passwords or verification codes.

## Features

- One input box (up to 500 characters) plus your experience level
- Three one-tap example tasks
- Five-step breakdown with progress checkboxes and a progress bar
- One-tap copy of the full plan
- No account, nothing stored

## Honest note: demo mode

This public version runs in **demo mode**: the breakdown logic is a
hand-written local rule/template engine that runs entirely in your browser.
It does **not** call any AI model and uses no tokens. A model interface
(OpenAI-compatible) exists in the local Node version but is not connected
in this demo.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Built for Merry Shipmas (Open Build) by 小步造物 (Xiaobu Zaowu).
