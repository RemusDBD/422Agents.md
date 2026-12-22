# 422Agents.md
Fix the issue of 422: Tree SHA does not exist

Known issue - [Git Data API: trees appear/disappear for hours, refs fail with 422 "Reference update failed" / "Object does not exist" — repo xinyuan-ai/xinyuan #215217](https://github.com/orgs/community/discussions/215217)

![](img/issues.png) <br>


Instead of hardcode
```
git -c credential.helper= push \
  "https://x-access-token:${TOKEN}@github.com/<owner>/<repo>.git" \
  <local_commit_sha>:refs/heads/impl/lora-kernel-ci
```

or messing up in troubleshooting nonsense between the conversation.

Setup your system prompt via [AGENTS.md](RemusDBD/422Agents.md/AGENTS.md) at the VERY BEGINNING.