# RIME pipeline

## sync.py pipeline

`others/scripts/sync.py` orchestrates the CI build. Steps:

1. **Download**: Fetches `iDvel/rime-ice` (main) and `gaboolic/rime-frost` (master) as zip archives
2. **Extract**: Unpacks into `temp_build/`
3. **Clean root**: Wipes all root files **except** those whitelisted by `.gitignore` `!/` patterns plus `.git/` and `temp_build/`
4. **Copy ice framework**: Copies `ICE_KEEP_FILES` (schemas, lua, opencc, en_dicts, default.yaml, configs) to root
5. **Copy frost dictionaries**: Copies `cn_dicts/` and `cn_dicts_cell/` to root
6. **Rewrite schema_list**: Replaces `default.yaml`'s `schema_list` with only `rime_ice` and `t9`
7. **Dictionary swap**: Reads `others/presets/rime_frost.dict.yaml`, rewrites `name: rime_frost` → `name: rime_ice`, writes to root `rime_ice.dict.yaml`
8. **Rewrite recipe**: Reads `others/recipes/full.recipe.yaml`, rewrites its `recipe` block (`Rx: all`), writes to root `recipe.yaml`
9. **Normalize line endings**: Strips `\r` from `.lua`, `.yaml`, `.txt`, `.dict`, `.schema` files

### ICE_KEEP_FILES

```text
custom_phrase.txt
default.yaml
en_dicts/
lua/
melt_eng.dict.yaml
melt_eng.schema.yaml
opencc/
radical_pinyin.dict.yaml
radical_pinyin.schema.yaml
rime_ice.schema.yaml
squirrel.yaml
symbols_v.yaml
t9.schema.yaml
weasel.yaml
```

### `.gitignore` dynamic whitelist

The base `.gitignore` starts with `*` (ignore everything), then allows directories with `!*/` and lists fixed files, path patterns and runtime directories after that

`get_clean_whitelist()` reads `.gitignore` lines starting with `!/` and takes the first path segment of each entry to protect its root directory, for example `!/others/presets/*.yaml` protects `others` and `!/.github/workflows/*.yml` protects `.github`. These protected root directories plus `.git/` and `temp_build/` are **protected from deletion** during `clean_root_directory()`. Everything else at root is wiped before each CI run

## CI behavior

### Build workflow (`.github/workflows/build.yml`)

`workflow_dispatch` only — manual CI with a workflow-level `concurrency` group (`sync-release`) serializing runs. The repository uses a dual-branch model: **`dev`** holds all editable source code, **`main`** is the default branch and holds a single-commit snapshot of the latest deployment-ready build

1. **Build**: Checks out `dev`, runs `sync.py` to merge upstreams, stages the full working tree with `git add -f .`, creates a parentless root commit via `git commit-tree`, then force-pushes that commit to both `main` and the `latest` tag. The commit SHA is exposed as the job output `sha`
2. **Releases**: Checks out `dev` to load local actions, waits until remote `main` resolves to the Build SHA, checks out that exact SHA, uses plum v1 compatibility mode (`plum_legacy=1`) to install 4 profile combinations via `rime-install` (plum clones the default branch `main`, so the remote SHA check must pass before install), compresses each to `.7z`, uploads to a rolling `latest` release
   - Remote `main` is checked before and after `Clone plum` with `wait-for-main`; the snapshot keeps `.github/` through the `.gitignore` whitelist so later local actions load from the snapshot

### Local actions

- `init-runner` — sets runner timezone and NTP
- `push-snapshot` — creates the snapshot root commit and force-pushes `main` and `latest`, outputting `sha`
- `wait-for-main` — polls remote `main` until it matches `expected_sha`
- `build-profiles` — installs the four profiles with plum v1
- `compress-profiles` — packages the four profiles into `.7z` archives and outputs `output_date`
- `release` — creates or updates the rolling release and uploads artifacts with retry

Push and release permissions come from repository Actions settings (Read and write workflow permissions) and branch/tag rulesets that allow GitHub Actions to force-update `main` and `latest`; the workflow does not declare `permissions`

### Release artifacts

| Archive              | Contents                          |
| -------------------- | --------------------------------- |
| `desktop.7z`         | Desktop (全拼, no grammar)        |
| `desktop-grammar.7z` | Desktop (全拼 + LMDG grammar)     |
| `mobile.7z`          | Mobile (全拼 + T9, no grammar)    |
| `mobile-grammar.7z`  | Mobile (全拼 + T9 + LMDG grammar) |

Archives are built with plum v1 `rime-install` (`plum_legacy=1`) — identical to a user running plum locally with the same flag. Unzip to the RIME user directory and redeploy

- **Single-commit main**: Every run replaces `main` and the `latest` tag with an unrelated root commit, so existing local clones need a fresh clone or hard reset to update
- **Local equivalent**: `python others/scripts/sync.py` — will purge root files, only run when you intend a full rebuild

## Dictionary swap

The script reads `others/presets/rime_frost.dict.yaml` (or falls back to frost's default), rewrites `name: rime_frost` → `name: rime_ice` in the YAML, and writes it to `rime_ice.dict.yaml` at the root. This makes the frost dictionary appear as rime-ice's main dictionary to the schema
