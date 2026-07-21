# Commitlint Config

> Just copy, paste, install and run husky - no need to read any docs.

This config extends `@commitlint/config-conventional` with custom rules, tense enforcement, and an interactive commit prompt via commitizen.

---

## Install

Copy and run the command for your package manager:

**pnpm**
```bash
pnpm add -D @commitlint/cli commitizen @commitlint/config-conventional @commitlint/types @commitlint/cz-commitlint @commitlint/prompt-cli commitlint-plugin-tense conventional-changelog-conventionalcommits husky inquirer
```

**npm**
```bash
npm install -D @commitlint/cli commitizen @commitlint/config-conventional @commitlint/types @commitlint/cz-commitlint @commitlint/prompt-cli commitlint-plugin-tense conventional-changelog-conventionalcommits husky inquirer
```

**yarn**
```bash
yarn add -D @commitlint/cli commitizen @commitlint/config-conventional @commitlint/types @commitlint/cz-commitlint @commitlint/prompt-cli commitlint-plugin-tense conventional-changelog-conventionalcommits husky inquirer
```

**bun**
```bash
bun add -d @commitlint/cli commitizen @commitlint/config-conventional @commitlint/types @commitlint/cz-commitlint @commitlint/prompt-cli commitlint-plugin-tense conventional-changelog-conventionalcommits husky inquirer
```

---

## Husky Setup

```bash
# Init husky
npx husky init

# Add commit-msg hook
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
```

.husky/pre-commit
```bash
pnpm format
git add -A .
```

---

## Commitizen Setup

Add this to your `package.json`:

```json
{
  "config": {
    "commitizen": {
      "path": "@commitlint/cz-commitlint"
    }
  },
  "scripts": {
    "commit": "cz"
  }
}
```

Now instead of `git commit`, run:

```bash
pnpm commit
# or
npm run commit
```

This launches an interactive prompt that guides you through writing a valid commit message.

---

## Allowed Types

| Type | Description |
|------|-------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `chore` | Other changes that don't modify src or test files |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `perf` | A code change that improves performance |
| `test` | Adding or correcting tests |
| `docs` | Documentation only changes |
| `style` | Formatting, missing semi-colons, etc |
| `build` | Changes to build system or external dependencies |
| `ci` | Changes to CI configuration files and scripts |

---

## Rules

### Subject

- Must be **lower-case**
- Must not be empty
- Max **70 characters**
- Must be written in **imperative tense** (e.g. `add feature` not `added feature`)
- Must **not contain emojis**

### Scope

- Must be **lower-case**
- Multiple scopes separated by `,` (e.g. `feat(auth,user): ...`)

### Body

- Must start with a **capital letter** (sentence-case)
- Must have a **blank line** before it

### Header

- No leading or trailing whitespace

---

## Custom Rules

### `check-breaking-change`

Enforces consistent and descriptive breaking change commits.

- If the type uses `!` (e.g. `feat!: ...`) or the subject contains the word `break`/`breaking`, a **body is required** explaining what changed and why.
- If the word `break`/`breaking` appears anywhere in the subject, body, or footer but the type does **not** use `!`, the commit is rejected with a suggestion to add `!`.

```
# ❌ Missing body
feat!: remove legacy auth endpoint

# ✅ Correct
feat!: remove legacy auth endpoint

Removed the /auth/legacy endpoint as it was deprecated in v2. Clients must migrate to /auth/v2.

# ❌ Breaking word without !
feat: breaking change to user schema

# ✅ Correct
feat!: breaking change to user schema
```

---

### `subject-check-noemoji`

Rejects commit subjects that contain emojis.

```
# ❌ Not allowed
feat: add dark mode ✨

# ✅ Correct
feat: add dark mode
```
