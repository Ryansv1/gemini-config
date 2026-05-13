---
name: using-git-worktrees
description: Use this whenever you need to create an isolated workspace. Optionally symlinks gitignored-but-active content (e.g., `data/`, `.env.local`) from the main worktree to prevent loss on cleanup.
---

<required>
*CRITICAL* Add the following steps to your Todo list using TodoWrite:

1. Find the worktrees directory.

- Check existing directories using the Bash tool: `ls -d .worktrees 2>/dev/null`
- If not found, ask me for permission to create a .worktrees directory
- If given permission, create `.worktrees`.

2. Verify .gitignore before creating a worktree using the Bash tool:

```bash
# Check if directory pattern in .gitignore
grep -q "^\.worktrees/$" .gitignore || grep -q "^worktrees/$" .gitignore
```

- If not found, add the appropriate line to the .gitignore immediately.

3. Create the worktree

- Come up with a good branch name based on the request.
- Create the worktree with the Bash tool: `git worktree add ".worktrees/$BRANCH_NAME" -b "$BRANCH_NAME"
- cd into the newly created path with the Bash tool: `cd $path`

4. Symlink shared gitignored content (conditional).

Some projects keep important, heavily-used content out of git — large datasets, machine-local config, generated artifacts — but still need it accessible from every worktree. Without symlinking, that content lives only in one worktree and is **permanently deleted** when the worktree is cleaned up.

The rule of thumb: **symlink anything that's gitignored AND heavily-used**. After creating the worktree and cd-ing into it, check the main worktree for each candidate. If it exists in main, symlink it; if not, skip — projects that don't use it are unaffected.

```bash
# Get the main worktree path (the repo root, NOT another worktree)
MAIN_WORKTREE=$(git worktree list | head -1 | awk '{print $1}')

# Symlink data/ if it exists in main
# (gitignored datasets, checkpoints, raw outputs — large and active)
if [ -d "$MAIN_WORKTREE/data" ] && [ ! -e data ]; then
  ln -s "$MAIN_WORKTREE/data" data
fi

# Symlink .env.local if it exists in main
# (machine-local env vars used at runtime)
if [ -f "$MAIN_WORKTREE/.env.local" ] && [ ! -e .env.local ]; then
  ln -s "$MAIN_WORKTREE/.env.local" .env.local
fi
```

The two examples cover common cases. If your project has another gitignored-but-active item (a model cache directory, a credentials file, etc.), add an analogous check.

**Why this matters:** real example — a researcher ran multi-hour experiments writing checkpoints to `data/checkpoints/`. After cleaning up the worktree where the experiment ran, the checkpoints were gone. With the symlink, they would have lived in the main worktree's `data/` and survived.

5. Auto-detect and run project setup.

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

- If there is no obvious project setup, you _MUST_ ask me.

6. Run tests to ensure the worktree is clean.

```bash
# Examples - use project-appropriate command
npm test
cargo test
pytest
go test ./...
```

**If tests fail:** Report failures, ask whether to proceed or investigate.

**If tests pass:** Report ready.

7. Report Location

```
New working directory: <full-path>
Shared symlinks: <list created — e.g., "data/, .env.local" — or "none">
Tests passing (<N> tests, 0 failures)
All commands and tools will now refer to: <full-path>
```

8. Understand that you are now in a new working directory. Your Bash tool instructions from here on out should refer to the worktree directory, NOT your original directory. This is ABSOLUTELY CRITICAL.

</required>

# Maintaining Working Directory in Worktree

CRITICAL: Once you create and enter a worktree, you must stay within
it for the entire session.

Rules:

1. Never use cd .. from within a worktree - It will eventually take
   you outside the worktree boundary
2. Always use absolute paths for commands - Use npm run lint from
   within the worktree, not cd .. && npm run lint
3. If you need to run root-level commands, use the full worktree path:
   <bad-example>
   cd .. && npm run lint
   </bad-example>
   <good-example>
   npm run lint # (from worktree root)
   </good-example>

<good-example>
cd /home/$USER/code/project/.worktrees/branch-name && npm run lint
</good-example>

4. Verify your location frequently:

```bash
pwd  # Should show .worktrees/branch-name in path
git branch  # Should show * on your feature branch, not main
```

5. If you accidentally exit the worktree:

- Immediately recognize it (check if you're on main branch)
- Navigate back: cd /full/path/to/.worktrees/your-branch
- Verify: git branch should show your branch, not main

Red Flags:

- Running git status and seeing "On branch main" when you should be on a feature branch
- Running pwd and NOT seeing .worktrees/ in the path
- Any cd .. command while in a worktree

# Accessing Symlinked Content

**Skip this section if step 4 didn't create any symlinks** — the discipline below only matters once symlinks exist.

A worktree-level symlink (e.g., `data/`) usually points one hop to the main worktree's copy. In some setups, the main worktree's copy is itself a symlink to a user-level shared location, making the worktree's `data/` a *chain*. The OS follows the chain transparently for normal file operations.

**Always access symlinked content through the relative path from within the worktree.** Don't resolve the symlink and use the underlying absolute path.

<good-example>
# Relative path from the worktree root — works regardless of how the chain is configured
checkpoint_path = "data/checkpoints/run_42.json"
with open(checkpoint_path, "w") as f:
    json.dump(state, f)
</good-example>

<bad-example>
# Resolving the symlink and reaching outside the worktree boundary
real_path = os.path.realpath("data")
checkpoint_path = f"{real_path}/checkpoints/run_42.json"  # don't do this

# Or hardcoding an absolute path to the resolved target
checkpoint_path = "/absolute/path/to/shared/data/root/<project>/checkpoints/run_42.json"  # don't do this
</bad-example>

**Why this matters:**

- The symlink chain may evolve (sync mechanism changes, user-level data root moves, repo gets renamed). Code that uses the relative path keeps working; code that hardcodes the resolved target breaks.
- On a different machine, the absolute target may not yet exist (e.g., file sync hasn't replicated). The relative symlink + check still works once the chain is in place; absolute paths fail before sync completes.
- Worktree boundary discipline: the rule "stay within the worktree" extends to file paths, not just `cd`. Reaching outside via the resolved target is the same kind of leak as `cd ..`.

If a tool *requires* an absolute path (some third-party CLIs don't accept relatives), construct it from the worktree root, not from the resolved symlink target:

<good-example>
absolute_data = f"{os.getcwd()}/data"  # worktree root + relative; the OS follows the chain transparently
</good-example>

# Quick Reference

| Situation                                       | Action                     |
| ----------------------------------------------- | -------------------------- |
| `.worktrees/` exists                            | Use it (verify .gitignore) |
| `.worktrees` does not exist                     | Check CLAUDE.md → Ask user |
| Directory not in .gitignore                     | Add it immediately         |
| Tests fail during baseline                      | Report failures + ask      |
| No package.json/Cargo.toml                      | Skip dependency install    |
| No shared gitignored content in main worktree   | Skip step 4 symlinks       |

# Common Mistakes

**Skipping .gitignore verification**

- **Problem:** Worktree contents get tracked, pollute git status
- **Fix:** Always grep .gitignore before creating project-local worktree

**Skipping shared-content symlinks when main has them**

- **Problem:** Gitignored content (datasets, machine-local config) lives only in the worktree and is permanently lost on cleanup
- **Fix:** Step 4's conditional bash checks handle this automatically; the mistake is bypassing or commenting out the checks. If main doesn't have the source files, skipping is correct.

**Assuming directory location**

- **Problem:** Creates inconsistency, violates project conventions
- **Fix:** Follow priority: existing > CLAUDE.md > ask

**Missing project installation**

- **Problem:** Tests and lint will fail, breaking the project
- **Fix:** Always install the project when creating a new worktree

**Proceeding with failing tests**

- **Problem:** Can't distinguish new bugs from pre-existing issues
- **Fix:** Report failures, get explicit permission to proceed

**Hardcoding setup commands**

- **Problem:** Breaks on projects using different tools
- **Fix:** Auto-detect from project files (package.json, etc.)

# Example Workflow

```
You: I'm using the Using Git Worktrees skill to set up an isolated workspace.

[Check .worktrees/ - exists]
[Verify .gitignore - contains .worktrees/]
[Create worktree: git worktree add .worktrees/auth -b feature/auth]
[Run npm install]
[Run npm test - 47 passing]

Worktree ready at myproject/.worktrees/auth
Tests passing (47 tests, 0 failures)
Ready to implement auth feature
```

# Red Flags

**Never:**

- Create worktree without .gitignore verification (project-local)
- Skip baseline test verification
- Proceed with failing tests without asking
- Assume directory location when ambiguous
- Skip CLAUDE.md check

**Always:**

- Follow directory priority: existing > CLAUDE.md > ask
- Verify .gitignore for project-local
- Auto-detect and run project setup
- Verify clean test baseline
