# dsa-grind

Daily DSA practice repo — solutions to a LeetCode course, organized by data structure / pattern.

## Structure

There's no fixed folder list — create a topic folder the first time you solve a problem in that topic (e.g. `arrays/`, `trees/`, `graphs/`), and reuse it from then on. Use short, kebab-case topic names.

Inside a topic folder, one file (or subfolder) per problem, named:

```
NNN-problem-slug.ext
```

`NNN` is the LeetCode problem number, `problem-slug` is the kebab-case title, `.ext` is whatever language the course uses (`.py`, `.java`, `.cpp`, `.js`, etc.). Example:

```
arrays/001-two-sum.py
trees/104-maximum-depth-of-binary-tree.py
```

If a problem needs notes beyond code (approach, complexity, edge cases), add a matching `.md` file: `001-two-sum.md`.

`templates/solution_template.py` has the boilerplate used for each new solution file (problem link, approach note, complexity, code, quick test).

## Workflow

1. Solve the problem on LeetCode first. Don't paste in a solution you haven't gotten to work there.
2. Copy the accepted solution into the right topic folder (create the folder if this is the first problem for that topic). Start from `templates/solution_template.py` if you want the structure (problem link / approach / complexity / code).
3. Update `PROGRESS.md` — add a row for the problem.
4. Commit **one problem per commit**, message format:

   ```
   <topic>: <problem-slug> (<difficulty>)
   ```

   Example: `arrays: two-sum (Easy)`

   If you revisit a problem later with a better approach, commit separately:
   `arrays: two-sum (Easy) - optimize to O(n)`

5. Push at the end of each session (or daily): `git push`.

Commit directly to `main` — this is a solo practice log, not a collaborative project, so branches/PRs just add friction. The commit history doubles as your solved-problems timeline (`git log --oneline` gives you a running log for free).

## Daily habit

- Aim for at least one commit per study day. A visible streak in `git log` / GitHub's contribution graph is good motivation and also makes it trivial to see when you skipped a topic.
- If you solve multiple problems in a session, still commit each one separately rather than batching — keeps history and `PROGRESS.md` diffs clean and makes it easy to find/revert a specific solution later.
- Weekly, skim `PROGRESS.md` to spot topics you're avoiding.
