# 15. Version Control Conventions

We agreed as a team to maintain a stable **main build at the end of every sprint**. This ensures that the project always has a working version that reflects the latest completed features.

For versioning, we use a simple incremental system:

- v0.1 → initial prototype  
- v0.2 → early development build  
- v0.3 → expanded feature set  
- v1.0 → first complete release version  

Each sprint ends with a merged and tested version pushed to the main branch.

---

## Git Workflow

We use Git as our version control system, with a structured branching approach:

- `main` → stable playable builds  
- `develop` → active development branch  
- `feature/*` → individual feature branches  

Each feature is developed in its own branch and merged into `develop` after review and testing.

---

## Sprint Builds

At the end of every sprint:

1. All completed features are merged into `develop`
2. The build is tested for stability
3. A new version tag is created (e.g. `v0.3`)
4. The version is merged into `main` as the **main build**

---

## Version History

| Version | Description | Sprint |
|--------|------------|--------|
| v0.1 | Initial project setup | Sprint 1 |
| v0.2 | Core movement + interaction systems | Sprint 2 |
| v0.3 | Gameplay loop + clue system | Sprint 3 |

---

## Screenshots / Builds

_Add images of your Git branches, tags, or builds here._

![Main branch overview](images/main-branch.png)  
![Version tags](images/version-tags.png)  
![Sprint build example](images/sprint-build.png)

---

## Notes

- Only stable and tested code is allowed in `main`
- Feature branches should never be directly pushed to `main`
- Every sprint must end with a working build