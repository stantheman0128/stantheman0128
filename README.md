# Stan Shih · 施博瀚

I'm Po-Han (Stan) Shih, a software developer in Taiwan. I build developer tools and debug Windows process, audio, and input issues.
I also work on reproducible computational math and AI-assisted workflows.

## Selected open-source contributions

### [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) · Windows workers and Claude Code hooks

- [Kept worker startup from flashing a console](https://github.com/thedotmack/claude-mem/pull/3529) and [quoted script paths containing spaces](https://github.com/thedotmack/claude-mem/pull/3293).
- [Stopped rebuilding `PATH` through a login shell on every hook invocation](https://github.com/thedotmack/claude-mem/pull/3453).
- [Prevented child processes from inheriting the listening socket and reclaimed spawn locks left by dead workers](https://github.com/thedotmack/claude-mem/pull/3309).
- [Restored automatic worker startup when Git Bash hooks encountered a stale `worker.pid`](https://github.com/thedotmack/claude-mem/pull/3306).

### [OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr) · Dictation and Windows desktop behavior

- [Joined Chinese transcript segments without inserting spaces between characters](https://github.com/OpenWhispr/openwhispr/pull/3783), while preserving spaces between Latin words.
- [Escaped apostrophes in PowerShell archive paths](https://github.com/OpenWhispr/openwhispr/pull/2031) and [used an ASCII-safe Whisper model cache for non-ASCII Windows profiles](https://github.com/OpenWhispr/openwhispr/pull/1514).
- [Limited the floating overlay's click target to the visible pill](https://github.com/OpenWhispr/openwhispr/pull/3234) and [hid console windows for recording and dictation helpers](https://github.com/OpenWhispr/openwhispr/pull/1234).

[All merged pull requests outside my account](https://github.com/pulls?q=is%3Apr+author%3Astantheman0128+is%3Amerged+-user%3Astantheman0128)

## Selected projects

- [Stan Mic Bridge](https://github.com/stantheman0128/stan-mic-bridge) streams microphone audio from a native macOS menu bar app to a Windows virtual microphone over Tailscale.
- [Codex Weekly Coordinator](https://github.com/stantheman0128/codex-weekly-coordinator) checks quota limits and deadlines before concurrent Codex sessions start new batches of work.
- [Math Notebook](https://github.com/stantheman0128/math-notebook) collects reproducible computations, Lean proofs, and interactive explanations, with [AI usage notes](https://github.com/stantheman0128/math-notebook/blob/main/AI_USAGE.md).

[Portfolio](https://stan-shih.com/) · [中文介紹](https://stan-shih.com/zh/about) · [LinkedIn](https://www.linkedin.com/in/po-han-stan-shih-39b713277/)
