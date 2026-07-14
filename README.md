# Password Strength Analyzer

A single-page web tool that evaluates the strength of a user-entered password in real time, entirely in the browser — no data is ever sent anywhere.

## Description

This project was built to satisfy the "Password Strength Analyzer" task: a tool that checks password length, complexity, and uniqueness, and suggests stronger alternatives when a password is weak.

As you type, the tool scores the password against six checks (length, mixed case, digits, symbols, common-password list, repeated/sequential patterns) and displays the result as a five-segment strength meter with a plain-language verdict (Very Weak → Strong). If the password scores low, it generates three stronger alternative passwords, each copyable with one click.

Password reuse against real-world breach databases (e.g. Have I Been Pwned) isn't checked, since that requires a server-side lookup so the raw password is never transmitted over the network — this is a natural next step if the project is extended with a backend.

## Features

- **Real-time strength scoring** — length, uppercase/lowercase mix, digits, symbols, and character variety
- **Pattern detection** — flags common leaked passwords (e.g. `password`, `123456`) and repeated/sequential runs (`aaa`, `123`, `abc`)
- **Visual strength meter** — five-segment "tumbler" style indicator, color-coded from red (weak) to green (strong)
- **Stronger alternatives** — auto-generated suggestions (capped at 20 characters) with one-tap copy
- **Show/hide toggle** — reveal or mask the typed password
- **20-character limit** on input, enforced both in the field and in generated suggestions
- **Fully client-side** — nothing is transmitted, logged, or stored; the analysis runs entirely in your browser

## How to use

1. Open `password-strength-analyzer.html` in any modern browser (double-click the file, or drag it into a browser window).
2. Type a password into the field.
3. Watch the strength meter and checklist update as you type.
4. If your password scores "Fair" or lower, review the suggested stronger alternatives and copy one if you like.
5. Click **SHOW** / **HIDE** to toggle whether the password is visible in plain text.

No installation, server, or internet connection is required — it's a single self-contained HTML file.

## Tech notes

- Vanilla HTML, CSS, and JavaScript — no build step, no dependencies.
- The password field uses a plain `<input type="text">` visually masked via CSS (`-webkit-text-security`) rather than `type="password"`, to avoid browser password-manager autofill overlays intercepting keystrokes. Masking falls back to plain text on non-Chromium/Safari browsers (e.g. Firefox) but remains fully functional.
- Strength scoring is rule-based (not a live entropy/crack-time estimate).

## Files

| File | Purpose |
|---|---|
| `password-strength-analyzer.html` | The complete, self-contained tool |
| `README.md` | This file |

## Possible extensions

- Server-side breach-database check using the k-anonymity model (like Have I Been Pwned's API), so the full password is never transmitted
- Passphrase-style suggestions instead of random character strings
- Adjustable minimum-length policy for organizational use
