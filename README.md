# .gitignore Template Library
## A Modular, Reusable Collection for Software Projects

---

## Purpose

This library provides a structured collection of `.gitignore` templates organized
by category. Each template is independently usable and designed to be combined
with others to generate a precise `.gitignore` for any project type.

Rather than maintaining a single, bloated `.gitignore`, this system lets you
compose only what you need — keeping your ignore rules readable, auditable, and
easy to update.

---

## Library Structure

```
gitignore-templates/
│
├── os/                                    # Operating System templates
│   ├── windows.gitignore
│   ├── macos.gitignore
│   └── linux.gitignore
│
├── languages/                             # Programming Language templates
│   ├── python.gitignore
│   ├── nodejs.gitignore
│   ├── csharp.gitignore
│   ├── java.gitignore
│   └── c-cpp.gitignore
│
├── editors/                               # Editor / IDE templates
│   ├── vscode.gitignore
│   ├── visual-studio.gitignore
│   └── jetbrains.gitignore
│
├── temp/                                  # Temporary & System File templates
│   └── temporary-files.gitignore
│
├── generate_gitignore.py                  # Shell script to combine templates
├── LICENCE                                # Licence
└── README.md                              # This file
```

---

## Template Index

### Operating Systems (`os/`)

| File                  | Covers                                               |
|-----------------------|------------------------------------------------------|
| `windows.gitignore`   | Thumbs.db, Desktop.ini, Recycle Bin, .lnk, dumps    |
| `macos.gitignore`     | .DS_Store, ._*, .Spotlight, .Trashes, iCloud files   |
| `linux.gitignore`     | Trash dirs, .directory (KDE), swap, thumbnail cache  |

### Programming Languages (`languages/`)

| File                  | Covers                                               |
|-----------------------|------------------------------------------------------|
| `python.gitignore`    | __pycache__, .venv, dist, .coverage, mypy, pytest    |
| `nodejs.gitignore`    | node_modules, dist, .env, logs, .eslintcache, .next  |
| `csharp.gitignore`    | bin/, obj/, NuGet packages, .vs/, test results       |
| `java.gitignore`      | *.class, target/, .gradle/, *.jar, *.war             |
| `c-cpp.gitignore`     | *.o, *.so, CMake, Make, Ninja, *.pdb, coverage       |

### Editors & IDEs (`editors/`)

| File                        | Covers                                             |
|-----------------------------|----------------------------------------------------|
| `vscode.gitignore`          | .vscode/settings.json, .history/, .vsls.json       |
| `visual-studio.gitignore`   | .vs/, *.suo, *.user, packages/, *.trx              |
| `jetbrains.gitignore`       | .idea/, *.iml, cmake-build-*, shelf/               |

### Temporary & System Files (`temp/`)

| File                        | Covers                                             |
|-----------------------------|----------------------------------------------------|
| `temporary-files.gitignore` | *.log, *.tmp, *.bak, *.swp, archives, secrets, DB  |

---

## How to Use

### `generate_gitignore.py` — Recommended (cross-platform)

The primary way to use this library is the Python generator tool.
It works on **Windows, macOS, and Linux** and requires **Python 3.7+** with
no third-party dependencies.

#### List available templates

```bash
python generate_gitignore.py --list
```

Output:
```
Available Templates
========================================

Operating Systems
  linux
  macos
  windows

Programming Languages
  c-cpp
  csharp
  java
  nodejs
  python

Editors & IDEs
  jetbrains
  visual-studio
  vscode

Temporary & System Files
  temporary-files
```

#### Generate a `.gitignore` using short names

```bash
python generate_gitignore.py python vscode macos
```

#### Generate using explicit category paths

```bash
python generate_gitignore.py languages/python editors/vscode os/macos
```

#### Write to a specific project directory

```bash
python generate_gitignore.py python vscode --output ~/projects/my-app/.gitignore
```

#### Overwrite an existing file without prompting

```bash
python generate_gitignore.py python vscode --overwrite
```

#### Full help

```bash
python generate_gitignore.py --help
```

---

### Option 2 — Manual Combination

Copy and paste the contents of the templates you need into your project's
`.gitignore`. Add a header to document which templates were combined:

```gitignore
# Generated .gitignore
# Templates: macOS + Python + VS Code + Temporary Files
# Generated: 2026-03-08

# [paste template contents here]
```

### Option 3 — Manual cat Command (Unix only)

```bash
cat os/macos.gitignore \
    languages/python.gitignore \
    editors/vscode.gitignore \
    temp/temporary-files.gitignore \
    > .gitignore
```

---

## Migrating from `combine.sh`

`generate_gitignore.py` is a full replacement for `combine.sh`.
The shell script is kept for reference but is no longer the recommended tool.

| combine.sh | generate_gitignore.py |
|---|---|
| `./combine.sh os/macos languages/python` | `python generate_gitignore.py macos python` |
| `./combine.sh ... --output path/.gitignore` | `python generate_gitignore.py ... --output path/.gitignore` |
| No template discovery | `python generate_gitignore.py --list` |
| No duplicate checking | Duplicates auto-detected with warning |
| Bash only (breaks on Windows) | Works on Windows, macOS, Linux |

---

## Recommended Combinations

### Python Web App (macOS developer, VS Code)
```
os/macos
languages/python
editors/vscode
temp/temporary-files
```

### Java Spring Boot (Windows developer, IntelliJ IDEA)
```
os/windows
languages/java
editors/jetbrains
temp/temporary-files
```

### Node.js / TypeScript (cross-platform team)
```
os/windows
os/macos
os/linux
languages/nodejs
editors/vscode
temp/temporary-files
```

### C# .NET (Windows developer, Visual Studio)
```
os/windows
languages/csharp
editors/visual-studio
temp/temporary-files
```

### C++ Systems Project (Linux developer, CLion)
```
os/linux
languages/c-cpp
editors/jetbrains
temp/temporary-files
```

---

## Design Principles

1. **Modular** — Each template covers exactly one concern and nothing else.
2. **Documented** — Every rule has a comment explaining what it ignores and why.
3. **Additive** — Templates are safe to combine; rules from multiple templates
   do not conflict with each other.
4. **Conservative** — Templates never ignore files that developers commonly
   want to commit (e.g., lock files, migration files, shared editor configs).
5. **Community-aligned** — Rules follow conventions from github/gitignore,
   language-specific official documentation, and popular open-source projects.

---

## Adding New Templates

Follow this structure for any new template:

```gitignore
# =================================
# Template: <Name>
# Category: <Category>
# =================================
# <Brief description of what this template covers and why.>


# ---------------------------------
# <Section Name>
# ---------------------------------
# <Comment explaining what these files are and why they're ignored.>
*.example
example-folder/
```

- Use consistent section headers (`# ---` underline style).
- Align comments above each rule group, not inline.
- Include a comment for every non-obvious pattern.
- Test patterns with `git check-ignore -v <filename>` before committing.

---

## Contributing

When updating templates:
- Check the latest [github/gitignore](https://github.com/github/gitignore) for
  new community-adopted patterns.
- Verify patterns against the current stable release of the relevant tool.
- Avoid wildcard patterns that are overly broad (e.g., `*.json` — too greedy).
- Document any deliberate exclusions with a `# NOTE:` comment.
