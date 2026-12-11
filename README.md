# AI-driven development tools

This repository contains reusable agent instructions and skills. Clone it on each machine before
configuring Copilot. The examples below use Windows and PowerShell; replace `<clone-path>` with
the absolute path to this repository.

## 1. Connect the instructions

Make these local files point to this repository's `instructions.md`:

1. `%USERPROFILE%\.copilot\copilot-instructions.md`
2. `%USERPROFILE%\.copilot\instructions\global-source.instructions.md`
3. `%USERPROFILE%\.copilot\instructions\personal.instructions.md`

In the first file, add the following text. Preserve any other instructions you still need.

```markdown
At the start of each new session, read and follow
`<clone-path>\instructions.md`.
```

In the other two files, use the same text and retain their `applyTo` frontmatter:

```markdown
---
applyTo: "**"
---

At the start of each new session, read and follow
`<clone-path>\instructions.md`.
```

Create missing parent directories and files as needed. Do not overwrite existing instructions
without reviewing them first.

## 2. Connect Copilot skills

Copilot's global skills directory can be a Windows directory junction pointing to this repository's
`skills` directory. The actual skill files then remain in this repository.

1. Check `%USERPROFILE%\.copilot\skills` for existing files, including hidden files. Preserve or
   migrate any existing skills first; do not remove a non-empty directory.
2. Close programs using the directory if needed. In PowerShell, set the repository path, then run:

   ```powershell
   $repo = '<clone-path>'
   $target = Join-Path $repo 'skills'
   $link = Join-Path $env:USERPROFILE '.copilot\skills'

   if (!(Test-Path -LiteralPath $target -PathType Container)) {
     throw "Skills target not found: $target"
   }
   if (Test-Path -LiteralPath $link) {
     $existing = Get-Item -LiteralPath $link -Force
     if ($existing.LinkType -or !(Test-Path -LiteralPath $link -PathType Container)) {
       throw "Inspect the existing path before replacing it: $link"
     }
     if (@(Get-ChildItem -LiteralPath $link -Force).Count -ne 0) {
       throw "Preserve or migrate existing skills before replacing: $link"
     }
     Remove-Item -LiteralPath $link
   }
   New-Item -ItemType Junction -Path $link -Target $target
   ```

3. Check `Get-Item "$env:USERPROFILE\.copilot\skills" | Format-List FullName,LinkType,Target`.
   Reload skills in Copilot or start a new session, then check whether `/m-review` appears. The
   junction makes the files available at Copilot's usual path; actual skill discovery depends on
   the Copilot client.

To create a new skill, add a directory under `skills` with a `SKILL.md` whose `name` matches the
directory name. The junction will expose it through the global skills path.
