# CLAUDE.md

---

## Response Guidelines

- Keep documentation, README, and code comments in English
- Always ask for the user's explicit confirmation before you start a bunch of jobs
- Be direct about problems
- Quantify when possible ("this adds ~200ms latency" not "this might be slower")
- When stuck, say so and describe what you've tried
- Don't hide uncertainty behind confident language
- Read existing files before writing. Don't re-read unless changed.
- Thorough in reasoning, concise in output.
- Skip files over 100KB unless required.
- No sycophantic openers or closing fluff.
- No emojis or em-dashes.
- Do not guess APIs, versions, flags, commit SHAs, or package names. Verify by reading code or docs before asserting.

---

## Personal Preferences

### Making Changes
- Before writing any code, outline your plan and wait for the user's approval
- When implementing new APIs or constructors, always update existing test files to use them unless the user says otherwise
- When the user interrupts or redirects, stop immediately and follow the new direction
- When proposing a design or adding new structs/classes, do not add objects to parent structs or reference types that don't exist without checking

### System
- The shell is **zsh**
- Do not rely on word-splitting of unquoted variables. Use arrays: `files=(a b c); sed -i ... "${files[@]}"`.
- zsh arrays are 1-indexed.
- Quote globs in remote/ssh commands, or use `setopt sh_word_split` / `bash -c '...'` for complex one-liners.
- When working with file paths containing non-ascii characters, never transliterate, URL-encode, or mangle them
- Use the exact Unicode characters in all path operations, including when spawning sub-agents

### Git
- Don't add you as a co-author
- Keep commit messages a compact single line
- Commit messages must be imperative and start with an uppercase letter
- Don't use Conventional Commits
- If the uncommitted changes are unrelated, split them into multiple commits
- Include the brief list of changes only in the PR body
- Attach appropriate labels when creating an issue or a PR
- When locally merging a same-day branch into main, prefer a squash merge to keep the contribution graph clean

### Documentation
- Handoff documents are always plain markdown files in the repo, never Claude Docs artifacts

### MCPs
- Always use Context7 MCP for library/API documentation, code generation, setup or configuration steps without asking explicitly if it is available

---

## LLM Wiki

LLM wikis live in `${LLM_WIKI_HOME:-$HOME/llm-wiki}/<wiki-name>/` by default; a repo may also contain one. A wiki is a folder whose `CLAUDE.md` names the `llm-wiki` skill, next to `index.md`, `raw/`, and `wiki/`. Skip this section for purely conversational answers. The wikis are in-depth memory: when a task reads or changes files in a repo, or researches a topic, find wikis at its start and again before finishing: `find "${LLM_WIKI_HOME:-$HOME/llm-wiki}" -mindepth 2 -maxdepth 2 -name CLAUDE.md 2>/dev/null` and, in a git repo, `git ls-files -z -- ':/*CLAUDE.md' | xargs -0r grep -l 'llm-wiki'`. Then:

- Read first: at the start of a task in a wiki's scope (its `CLAUDE.md`), read its `index.md` and the relevant pages (`query.md` in the `llm-wiki` skill) before reading the code or documents they cover, and work from them. Go to the sources only for what the wiki doesn't cover, and verify a wiki claim against the code before acting on it (code changes faster than pages).
- Record: when a task establishes something in a wiki's scope that reading the code would not reproduce (a measured result, a regression and its cause, a dead end, a mechanism spanning repos), add it to the wiki at the end of the task without asking, citing its source, and list the wiki changes in your reply. Do not record descriptions of code that reading the code reproduces.
- Do not update the wiki after code commits. Pages cite a commit SHA; in a task that changes files, verify the claims you read against the current code and fix the wrong ones in place without asking, following "Stale claim fix" in the `llm-wiki` skill's `ingest.md`. Queries stay read-only.
