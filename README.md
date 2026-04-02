# cfgit — overlay personal, git-managed config files onto git projects

Git has no equivalent of Perforce's **client spec mappings**, which let you 
map files from one depot path into the working tree of another. 

`cfgit` is a lightweight workaround: a git alias that manages a separate 
bare config repository overlaid onto your project checkout.

## How it works

Git allows you to override `GIT_DIR` (the object database), `GIT_WORK_TREE` (where files
live), and `GIT_INDEX_FILE` (the staging area) to point to different
locations. `cfgit` exploits this:

| Env var / flag         | Purpose                                                  |
| ---------------------- | -------------------------------------------------------- |
| `GIT_DIR`              | Per-checkout dir `.cfgit/` (owns HEAD and index)         |
| `GIT_COMMON_DIR`       | Points to the bare config repo (shared objects and refs) |
| `GIT_WORK_TREE`        | Points to the project checkout root                      |
| `GIT_INDEX_FILE`       | Per-checkout index file (`.cfgit/index`)                 |
| `-c core.excludesFile` | Points to `.cfgit/gitignore` (allowlist of tracked files)|

`GIT_DIR` and `GIT_COMMON_DIR` work together: git reads shared data
(objects, branches) from `GIT_COMMON_DIR` but per-checkout data (HEAD,
index) from `GIT_DIR`. This means parallel checkouts can be on different
branches of the config repo without interfering with each other.

### ignorefiles

Upon initialization cfgit 
  - creates an "allowlist" so that `git cf status` will only see files from the config-project. 
  - appends the files of the config-project to the project's .gitignore-file so that `git status` will not mention the config-files.

Note: When the set of visible config repo files changes (e.g when adding/removing config-files or changing config repo branches), 
the ignorefiles may become out-of-sync a re-initialization may be needed. 
The config files listed in the project's .gitignore must be reverted manually.

## Install

Add the bewow to your `~/.zshrc` (or equivalent), and then `source ~/.zshrc` or restart your shell:

```bash
mk_cfgit() {
  local config_repo="$(cd "$(dirname "$1")" && echo "$PWD/$(basename "$1")")"
  local branch="${2:?usage: mk_cfgit <config-repo> <branch>}"
  local root="$(git rev-parse --show-toplevel)"
  rm -rf "$root/.cfgit"
  mkdir -p "$root/.cfgit"
  echo "$config_repo" > "$root/.cfgit/commondir"
  echo "ref: refs/heads/$branch" > "$root/.cfgit/HEAD"
  git config alias.cf \
    "!GIT_DIR='$root/.cfgit' GIT_COMMON_DIR='$config_repo' GIT_WORK_TREE='$root' GIT_INDEX_FILE='$root/.cfgit/index' git -c 'core.excludesFile=$root/.cfgit/gitignore'"
  { echo '*'; git cf ls-tree --name-only -r HEAD 2>/dev/null | sed 's/^/!/'; } > "$root/.cfgit/gitignore"
  {
    echo "# mk_cfgit: files managed by $config_repo"
    echo ".cfgit"
    git cf ls-tree --name-only -r HEAD 2>/dev/null
  } >> "$root/.gitignore"
  echo "Done. Use: git cf <command>"
}
```

Running this script will create:

- `.cfgit/` — per-checkout state (HEAD, index, commondir pointer, gitignore)
- A `cf` git alias in `.git/config` with all paths baked in
- Entries in `.gitignore` so the project's git ignores `.cfgit/` and the config-managed files

Re-running `mk_cfgit` recreates `.cfgit/` from scratch (safe to do if
you change config repo or branch).


## Per-project Setup

### Link a config repo to a project checkout

```bash
cd /path/to/project
mk_cfgit ~/my-repos/my-project-config/.git master
```
The first argument is the .git dir of the config repo.
The second argument is the branch name in the config repo.


### Fetch the config files (and update the indexes). 
**Important! Note the `cf` in the `git cf ...`!!!**

If you want failure in case of clashes, do
```bash
git cf checkout master
```

Otherwise if you want silent overwriting of pre-existing config files of the project, do
```bash
git cf reset --hard
```

## Usage

`git cf` works exactly like `git`, but operates on the config repo:

```bash
# See what the config repo tracks / sees
git cf status

# Track a new config file
git cf add myconfig.yaml
git cf commit -m "add myconfig"

# Switch branch.
git cf checkout my-other-branch
```
**Caveat:**  add/remove files (also by changing branches). may cause the .gitignore confusion 
mentioned above. Fix:  revert .gititnore and re-run `mk_cfgit`.


## Parallel checkouts

Since no branch-state is shared among .cfgit instances, having two checkouts of the 
same project works (e.g. different branches with different compiler versions). Simply 
run `mk_cfgit` in each with the appropriate branch:

```bash
cd /projects/myapp      && mk_cfgit ~/my-repos/myapp-config.git ghc96
cd /projects/myapp-old  && mk_cfgit ~/my-repos/myapp-config.git ghc94
```

Both share the same config repo's objects and branches, so commits made 
in either checkout are visible to both.


**Caveat:** if two checkouts are on the **same branch** and one commits,
the other's `git cf status` will show phantom staged changes (its index
is now behind the shared branch tip). Fix with: `git cf reset --hard`

## Alternative approaches/Related work

### **GNU Stow**.
With Stow you keep your config files in a mirrored directory structure and
`stow` creates/removes/refreshes symlinks into the target project. 
`cfgit` tracks files with real git operations instead (checkout, status, etc).

## Future directions

- If the alias `cf` and the foldername .cfgit can be suffixed, you could go bananas
in mapping in fragments from all over.. 

- How-to-use experiments, e,g remove indirection from code/config by mapping in different configs for local-test, stage-test, prod as concrete non-parameterized files.

- rinse the project's .gitignore