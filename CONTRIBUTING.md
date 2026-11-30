# Contributing to IndeMarket

We welcome contributions to IndeMarket! Follow this guide to submit bug reports, suggest improvements, and propose code changes.

---

## 1. Development Process

1. **Fork or Branch**: Create a feature branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. **Branch Naming Conventions**:
   - `feat/*`: New user-facing or technical features.
   - `fix/*`: Bug repairs and defect patches.
   - `docs/*`: Additions or revisions to documentation.
   - `refactor/*`: Code restructuring without functional behavior shifts.
   - `ci/*`: Adjustments to GitHub Actions or build scripts.

3. **Install & Verify**:
   ```bash
   npm install
   npm run lint
   npm run build
   ```

---

## 2. Commit Message Guidelines

We follow Conventional Commits:

```
<type>(<scope>): <subject>

[optional body]
```

### Examples:
- `feat(escrow): add automated receipt security hash generation`
- `fix(auth): prevent form submission during loading states`
- `docs(api): document /api/related-products schema and fallbacks`

---

## 3. Pull Request Standards

Before opening a pull request:
1. Ensure all TypeScript checks pass (`npm run lint`).
2. Verify that `npm run build` succeeds cleanly.
3. Provide a clear description in your pull request explaining the problem, the solution, and any visual UI changes.
4. Link any related issues or discussions.
