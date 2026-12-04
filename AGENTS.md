# labops-montage — instructions for Codex

This repository is the labops reels-montage skill. It runs locally on the user's
computer through your shell: Python scripts in `scripts/` plus ffmpeg. It works the
same way under any computer-side agent that has shell access to the machine.

**The full operating instructions live in `SKILL.md` in this repository. Read `SKILL.md`
now and follow it exactly** — setup (section 0), file handling, the step-by-step montage
flow, and every **[approval]** gate where you must wait for the user before continuing.

Key points (see `SKILL.md` for the detail):

- Talk to the user in their language, simply, no technical detail unless asked. Before
  installing anything, say in one line what and why.
- Scripts run with `python3 scripts/<name>.py`; every script has `--help`.
- Setup once: ffmpeg 7.1+, `pip install -r requirements.txt`,
  `python3 -m playwright install chromium`, Node.js 22+ for animated graphics.
- Keys go to `~/.config/labops-montage/keys.env`, one `NAME=value` per line. Never print
  keys back to the user — give them the command to open the file and paste the key themselves.
- If you run as a Telegram agent, the user does not see your terminal — everything they
  must see goes into the chat.
