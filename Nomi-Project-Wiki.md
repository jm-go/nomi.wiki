## 1. Purpose
Nomi uses AI to suggest meal ideas that are realistic for that user, reduce food waste, and make "what do I cook today?" easier.

---

## 2. Git Workflow & Collaboration

### 2.1 Branch Naming
Use short, clear branch names that describe the purpose of the change.

```text
feature/<short-description>    → new feature
fix/<short-description>        → bug fix
chore/<short-description>      → maintenance / tooling / deps
```
Examples:

- feature/ingredient-input-ui
- fix/api-null-ingredients
- chore/update-dependencies

---

### 2.2 Commit Message Convention
We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard.

**Format:** 

`<type>(<scope>): <short summary>`

**Explanation:**
- **type** → what kind of change it is  
- **scope** → which part of the codebase (e.g. `ui`, `api`, `db`) etc.
- **short summary** → concise, written in the imperative mood

**Allowed types:**

| Type | Description |
|------|--------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Maintenance, tooling, or dependencies |
| `build` | Build system or external dependencies |
| `test` | Adding or modifying tests |

**Examples:**

- feat(ui): add fridge ingredient auto-suggestion
- fix(api): handle missing ingredient input gracefully
- chore: update ESLint and Prettier configs

---

### 2.3 Pull / Merge Request Guidelines
- One PR/MR = one logical change (feature, fix, or chore).  
- Title should follow the same convention as commits.  
  - Example: `feat(ui): add ingredient search bar`  
- Reference related issues in the description (e.g. `Closes #23`).  
- Each PR requires **at least one reviewer’s approval**.  
- After merging, **delete the branch**.

---