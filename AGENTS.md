## GitHub Commit & Ref Rules
- Push commits over `git push` (single packfile) or GraphQL `createCommitOnBranch` with `expectedHeadOid`. Do not chain separate REST `create_tree` -> `create_commit` -> `update_ref` calls.
- If forced onto the REST Git Data API, read `commit.tree.sha` from `GET /git/commits/{sha}` (never pass a commit SHA as a tree SHA) and verify `GET /git/trees/{tree_sha}` returns `200` before calling `POST /git/commits`.
- Never write "current branch head" or self-referential commit SHAs inside tracked files; Git refs track `HEAD`, not file contents.
