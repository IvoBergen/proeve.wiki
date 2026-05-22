# Version Control Conventions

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

## Notes

- Only stable and tested code is allowed in `main`
- Feature branches should never be directly pushed to `main`
- Every sprint must end with a working build

Demo / Build

## Build Link

You can download the latest playable build here:

https://github.com/IvoBergen/proeve/releases/tag/untagged-338e56d51bda350ccf7d

---

## Instructions to Play

To run the game correctly, follow these steps:

1. Download and extract the build files  
2. Locate the folder named `Data`  
3. Rename it to:  

   **ZeebeeldOperator V0.1_Data**

4. Launch the executable file to start the game

---

## Notes

- Make sure all files stay in the same directory after extraction  
- If the game does not start, double-check the folder name  
- Do not move individual files outside the build folder