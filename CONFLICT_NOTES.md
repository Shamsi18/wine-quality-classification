# Merge Conflict Notes

## What happened
The first sentence under `## Project goal` in `README.md` was a placeholder line:

```
Placeholder: project goal to be refined in the proposal.
```

I edited **that same line** on two branches:

- **`main`** (commit "README: state project goal on main"):
  `Goal (main branch): predict the quality score of Vinho Verde wine from its chemical measurements.`
- **`proposal`** (commit "README: state project goal as in the proposal"):
  `Goal (proposal branch): classify wines as good (quality >= 7) or not good using KNN and Random Forest.`

Because both branches changed the same line differently since their common ancestor, Git could not merge automatically. Running `git merge main` while on `proposal` (the same thing GitHub asks for when a Pull Request shows "This branch has conflicts") stopped with:

```
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

Git marked the file with conflict markers (`<<<<<<< HEAD`, `=======`, `>>>>>>> main`).

## How I resolved it
1. Opened `README.md` and read both versions. They were not contradictory: `main` described the task generally (predict quality from chemistry), while `proposal` gave the precise formulation from the proposal (binary good / not good, KNN plus Random Forest).
2. Rather than pick one side, I wrote a single line that keeps the content of both and removed all conflict markers:
   `Goal: classify Vinho Verde wines as good (quality >= 7) or not good from their chemical measurements, using KNN with a Random Forest comparison.`
3. Checked that no `<<<<<<<`, `=======` or `>>>>>>>` markers remained (`grep`).
4. Staged the file (`git add README.md`) and completed the merge with `git commit`.
5. Merged `proposal` into `main` (Pull Request merge), which is now conflict-free.

## Lessons learned
- Conflicts happen when two branches change the same lines; they are not errors, just a request for a human decision.
- Resolve on the feature branch (merge `main` into `proposal`) so `main` stays clean.
- Read both sides before choosing: the best resolution often combines them.
