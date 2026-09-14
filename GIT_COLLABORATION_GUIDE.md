# Git & GitHub Collaboration Guide
> **Step-by-step workflow for a 4-member student project**

---

## 1. Branch Strategy
- `main`: Stable final submission code
- `dev`: Shared development / integration code
- `feature/*`: Individual member working branches

---

## 2. Recommended Member Branches & Responsibilities
- **Member 1**: `feature/auth` $\rightarrow$ Authentication & Login (`backend/src/auth/`)
- **Member 2**: `feature/user` $\rightarrow$ User & Profile (`backend/src/user/`)
- **Member 3**: `feature/product` $\rightarrow$ Product / Database API (`backend/src/product/`)
- **Member 4**: `feature/frontend` $\rightarrow$ Frontend UI (`frontend/src/`)

---

## 3. Quick Command Sheet

### Start work on feature
```bash
git switch dev
git pull origin dev
git switch -c feature/name
```

### Commit & Push
```bash
git status
git add .
git commit -m "feat: describe change"
git push -u origin feature/name
```

### Pull Request Rule
- Target Branch: **`dev`**
- Require PR review approval before merging.
