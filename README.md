# Claude Code + Codex CLI on Windows — field notes

Running Claude Code and the OpenAI Codex CLI **in the same folder, on Windows**.

Almost every guide for these tools assumes macOS or Linux. This repository collects the
failures I actually hit on Windows and the fixes that worked, so the next person does not
spend the same days on them.

Everything here was verified on my own machine. Where I am unsure, I say so.

| | |
|---|---|
| OS | Windows 11 |
| Shell | PowerShell 5.1 + Git Bash |
| Tools | Claude Code, Codex CLI |
| Locale | Korean (ko-KR) — relevant for the encoding section |

---

## 1. Codex silently ignores your project instructions

**Symptom.** Codex behaves as if your `AGENTS.md` does not exist. No error, no warning.
It just acts without the rules you wrote.

**Cause.** Codex discovers instruction files like this:

> Walk up from the current working directory looking for one of `project_root_markers`.
> If found, concatenate every `AGENTS.md` from that root down to the cwd.
> **If no marker is found, read only the cwd.**

The default marker list is `.git` — and nothing else.

If your working folder is not a git repository, Codex never finds a root. Start it in a
subfolder and it reads that one folder only. My 12 KB rules file one level up was never
loaded, not once.

This is easy to miss because non-repo working folders are normal on a research or
engineering machine: simulation output, measurement data, a notes vault.

**Fix.** Two lines in `~/.codex/config.toml`:

```toml
project_root_markers = [".git", "AGENTS.md", "CLAUDE.md"]
project_doc_fallback_filenames = ["CLAUDE.md"]
```

- Line 1 — treat any folder holding `AGENTS.md` or `CLAUDE.md` as a project root.
- Line 2 — if a folder has no `AGENTS.md`, fall back to `CLAUDE.md`. This lets Codex read
  a Claude Code project file directly, with no duplicate file to keep in sync.

Watch the size budget: `project_doc_max_bytes` defaults to 32768 (32 KB). Files in
different trees are not summed, only the chain from root to cwd.

**Verify it, do not assume it.** See section 3.

---

## 2. Two gotchas that follow from how discovery works

**Creating `AGENTS.md` or `CLAUDE.md` in a subfolder cuts off the rules above it.**
That subfolder becomes the root, so parent instructions stop loading. If you need
subfolder-specific rules, use `AGENTS.override.md` instead.

**You cannot stop caring where you launch from.** Codex walks up from the cwd, so the
directory *is* the context. That is a feature — but it also means project-specific rules
follow you everywhere inside that tree, including into unrelated work.

---

## 3. Verify config changes without spending usage

```powershell
codex debug prompt-input
```

Dumps the prompt that would actually be sent to the model, as JSON. **No API call, no
usage consumed.** Run it before and after a config change and you have a diff instead of a
hunch.

You can override config inline for an A/B check:

```powershell
codex debug prompt-input -c "project_root_markers=[\".git\"]"
```

This single command would have saved me the whole of section 7.

---

## 4. PowerShell ExecutionPolicy blocks every global npm command

**Symptom.** `codex`, `npm`, and most other globally installed commands fail. Running
`codex.cmd` explicitly works. Running `codex` does not.

**Cause.** Global npm commands install a `.ps1` shim, and PowerShell resolves the `.ps1`
before the `.cmd`. If `CurrentUser` and `LocalMachine` policies are both `Undefined`,
Windows falls back to `Restricted`, which blocks every `.ps1`. So every one of those
commands is blocked, while the `.cmd` next to it runs fine.

Check first:

```powershell
Get-ExecutionPolicy -List
```

**Fix:**

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Scripts you wrote locally run; scripts downloaded from the internet still require a
signature. Revert with `-Scope CurrentUser Undefined`.

---

## 5. Hooks: the CLI and the desktop app are not the same screen

In the **Codex CLI**, `/hooks` is the approval UI. When `Installed` and `Active` match,
your hooks are approved and live.

In the **Codex desktop app**, `/hooks` is *not* an approval UI. The agent reads your
config and reports it back. It looks similar and means something different.

**Not every hook event is supported.** My plugin set defines 9 hooks; Codex runs 8.
`SubagentStart` is not supported, which means that plugin's rules do not reach Codex
subagents. Check the count rather than trusting that your plugin "is installed".

**Do not use `--dangerously-bypass-hook-trust`.** The name is accurate.

---

## 6. Plugins across both tools

Codex reads the Claude Code marketplace format (`.claude-plugin/marketplace.json`)
directly, so the same plugin can be installed on both sides:

```powershell
codex plugin marketplace add <owner>/<repo>
codex plugin add <plugin>@<marketplace>
```

Update on the Claude Code side with
`claude plugin update <plugin>@<marketplace>` — it takes effect after a restart.

**Keep versions identical on both sides.** Divergent versions give you two agents
following two different rule sets in one folder, and the symptom looks like
nondeterminism rather than a version mismatch.

**Plugin updates silently revert hand-edited hook paths.** I had patched a hook to use an
absolute Git Bash path because it was resolving to WSL instead; updating the plugin wiped
the patch. Keep a note of any hook you edit by hand, and re-check after every update.

Review-gate style features that loop two agents against each other are worth leaving off
unless you want them — the official README warns they burn usage limits quickly.

---

## 7. Three things I assumed, and got wrong

Writing these down because the pattern matters more than the individual mistakes.

1. **Where a global install actually landed.** Installing with `npm install -g` from inside
   a sandboxed desktop app can be redirected (MSIX) into an app-private folder. The command
   worked inside the app, so I concluded it would work in the user's own terminal. It did
   not. **Check the environment from the terminal you will actually use.**
2. **That the desktop app's `/hooks` was the CLI's approval screen.** Same command name,
   different thing.
3. **The hook count.** I reported 9 from the config file. Codex supported 8.

Every one of these was checkable for free — `codex debug prompt-input` and the CLI `/hooks`
screen both answer directly. I stated instead of checking. That is the actual lesson.

---

## 8. Windows / non-English locale notes

- **Do not put non-ASCII string literals in `.ps1` files.** Windows PowerShell 5.1 reads
  `.ps1` as ANSI, and the parser breaks on them — often with an error that points nowhere
  near the real line. Use Unicode escapes, or keep those strings out of the script.
- **Do not name PowerShell functions `Cat`, `Sc`, `Mv`, `Rd`.** Built-in aliases win, with
  no warning, and you get silent wrong behaviour instead of an error.
- `robocopy /E` **follows junctions**; `Get-ChildItem -Recurse` does **not**. So a size
  check looks clean while the copy pulls in everything behind the link. Add `/XJ`, and
  check for junctions first:
  ```powershell
  Get-ChildItem <path> -Recurse -Force -Directory | Where-Object LinkType
  ```
- **Delete a junction with `cmd /c rmdir "<path>"`.** `Remove-Item` in PowerShell 5.1 can
  delete the *contents of the target* instead of just the link.

---

## Contributing

If you hit a Windows-specific failure with either tool, open an issue with your OS build,
shell, and tool version. I would rather collect real cases than guess at them.

## Status

Written from working notes, not from a clean-install test matrix. If something here does
not reproduce on your setup, that is useful information — please open an issue.
