# OFPA Test Repository

Test project for [SourceGit](https://github.com/sourcegit-scm/sourcegit) — specifically [PR #2068](https://github.com/sourcegit-scm/sourcegit/pull/2068) which adds Unreal Engine OFPA filename decoding.

No Unreal Engine installation required.

## How to test

1. Clone this repo
2. Open it in SourceGit
3. Go to **Repository Configuration → GIT** tab
4. Enable **"Decode Unreal Engine OFPA file names"**
5. Browse commit history — hash filenames will be replaced with human-readable actor names

## Restore stash (optional)

```bash
git fetch origin refs/stash:refs/stash
```

After this, the stash will appear in SourceGit's Stashes tab.
