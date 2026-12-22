## GitHub Commit & Ref Rules
- Push commits over `git push` (single packfile) or GraphQL `createCommitOnBranch` with `expectedHeadOid`. Do not chain separate REST `create_tree` -> `create_commit` -> `update_ref` calls.
- If forced onto the REST Git Data API, follow `.github/skills/github-commit/SKILL.md` and verify `GET /git/trees/{tree_sha}` returns `200` before calling `POST /git/commits`.
- Never write "current branch head" or self-referential commit SHAs inside tracked files; Git refs track `HEAD`, not file contents.
