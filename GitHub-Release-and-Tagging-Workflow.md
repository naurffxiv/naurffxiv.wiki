# GitHub Release and Tagging Workflow

## TL;DR

- All development is merged into `dev`.  
- Releases happen when `dev` is merged into `main`.  
- Tag every release from `main` with a `v` prefix (e.g., `v1.4.0`).  
- GitHub Releases include all commits between tags.  
- Hotfixes go directly to `main`, are cherry-picked into `dev`, and tagged (e.g., `v1.4.1`).  
- Always keep `main` production-ready.  
- Maintain accurate milestones.  
- Use [Semantic Versioning](https://semver.org/) for all tags. (major.minor.patch)

---

## Release Process Overview

We use **GitHub Releases** to track official versions of the repository.  
Each release is defined by a **tag** created on `main`.

> GitHub Releases include all commits between the last and current tag. You cannot manually pick specific commits.

---

## Regular Release Steps

1. Finalize all work in `dev`.
2. Review milestone:
   - Close finished issues.
   - Move unfinished ones to the next milestone.
3. Merge `dev` into `main`.
4. Create a new annotated tag on `main` (e.g., `v1.4.0`).
5. Draft and publish the GitHub Release.
6. Create and plan the next milestone in `dev`.

### Workflow Diagram
```
[main] -- Tag v1.3
    ↓
[dev] → work on milestone
    ↓
Review milestone
    ↓
Merge dev → main
    ↓
Tag v1.4
    ↓
Publish GitHub Release
    ↓
Start next milestone in dev
```

---

## Hotfix Workflow

1. Commit hotfix directly to `main`.
2. Tag it (e.g., `v1.4.1`).
3. Cherry-pick the commit into `dev`.
4. Optionally, publish a patch release.

```
[main] -- Tag v1.4
    ↓
Hotfix committed
    ↓
Tag v1.4.1
    ↓
Publish Patch Release
    ↓
Cherry-pick hotfix into dev
```

---

## Managing Milestones

| Event | Action |
|-------|--------|
| New feature or fix | Add to milestone |
| Delay in work | Move to future milestone |
| Before release | Review milestone content |
| Routine review | Every 2–3 weeks |

> Milestones must reflect reality, not just intentions.

---

## Release Checklist

- [ ] Finalize milestone work in `dev`.
- [ ] Clean up milestone:
  - [ ] Close completed items.
  - [ ] Move leftovers forward.
- [ ] Merge `dev` into `main`.
- [ ] Tag release on `main`.
- [ ] Publish GitHub Release.
- [ ] Apply and tag hotfixes if needed.
- [ ] Cherry-pick hotfixes to `dev`.
- [ ] Set up next milestone.

---

## Git Commands Reference

### Merge dev into main
```bash
git checkout main
git pull origin main
git merge dev
git push origin main
```

### Tag and Push
```bash
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

### Draft GitHub Release
Go to **GitHub → Releases → Draft New Release**, pick the new tag.

### Apply a Hotfix
```bash
git checkout main
# make fix
git commit -am "Hotfix: critical bug"
git push origin main

git tag -a v1.4.1 -m "Hotfix release v1.4.1"
git push origin v1.4.1
```

### Cherry-pick to dev
```bash
git checkout dev
git pull origin dev
git cherry-pick <commit-hash>
git push origin dev
```

---

## Helpful Git Commands

| Purpose | Command |
|--------|---------|
| View commits between tags | `git log v1.3..v1.4` |
| List all tags | `git tag` |
| Delete local tag | `git tag -d v1.4` |
| Delete remote tag | `git push --delete origin v1.4` |

---

## Notes

- Tags are public, immutable references.
- Only tag from `main`.
- Avoid rebasing shared branches.
- Use annotated tags (`-a`) not lightweight.

### References
* https://git-scm.com/book/en/v2/Git-Basics-Tagging
* https://karma-runner.github.io/1.0/dev/git-commit-msg.html
* https://sparkbox.com/foundry/semantic_commit_messages
* https://www.conventionalcommits.org/en/v1.0.0/
* https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository
* https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
* https://docs.github.com/en/repositories/releasing-projects-on-github/viewing-your-repositorys-releases-and-tags
* https://cli.github.com/manual/gh_release_create
* https://dev.to/jonasbn/why-and-how-should-you-write-a-good-change-log-4kp0
* https://docs.github.com/en/rest/git/tags?apiVersion=2022-11-28
* https://git-scm.com/docs/git-cherry-pick