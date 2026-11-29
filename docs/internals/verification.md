# How this repository is verified

`task ci` is the full gate suite (see `CONTRIBUTING.md`). The part of it that belongs to this repository is
`task lint` (a syntax check of the two scripts) and `task test:unit` (both scripts on a made-up `HOME`, with
made-up input in the shape Claude Code sends).

Two things it does not cover:

- **How the line looks in Claude Code.** Point `statusLine` at your checkout's `src/statusline.sh` (see
  `README.md`), restart Claude Code and look at the colours and the layout.
- **What Claude Code sends.** The tests write their input themselves, so a field that Claude Code renames or
  drops goes unnoticed. Compare the fields the script reads with the
  [status line documentation](https://code.claude.com/docs/en/statusline).
