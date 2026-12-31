# RIME configuration

## RIME modular config rules

These five rules govern the entire include architecture:

### Rule 1: Flat archive + namespace prefixing

All preset files reside flat in `others/presets/` — no subdirectories. File names use `[environment]_[name].yaml` (e.g. `common_`, `desktop_`, `mobile_`). The prefix provides alphabetical grouping equivalent to subdirectories with cleaner path resolution

### Rule 2: Global root resolution + suffix omission

RIME resolves all `__include` paths from the **user data root** — physical relative paths like `../` are not supported. RIME auto-appends `.yaml` to include paths, so references must **omit the `.yaml` suffix** (e.g. `others/presets/common_algebra:/algebra`). For files named `xxx.custom.yaml`, the include must use `xxx.custom` (retaining the mid-segment)

### Rule 3: Flat key navigation forbidden

`__include` paths use `/` for hierarchical node traversal. A **flat key** like `speller/algebra:` (slash embedded in YAML key name) **cannot** be addressed directly (e.g. `:/patch/speller/algebra` fails). Instead, target the parent clean key (e.g. `:/patch`) — RIME recursively loads all children, safely including the flat key

### Rule 4: De-patched intermediate nodes

Shared config library files (intermediate presets) must **not** wrap content in a `patch:` container. They output clean root keys like `algebra:` or `resets:`. This keeps include targets simple (`:/algebra`) and avoids flat-key navigation issues

### Rule 5: Surgical flat-key patching at entry points

Entry point files that merge into RIME's root `.custom.yaml` **must** use flat keys like `speller/algebra:` inside their `patch:` block. This ensures the patcher performs **incremental merge** (preserving sibling keys like `alphabet`, `delimiter`) rather than **whole-tree replacement** (which would erase them)

## Modular include architecture

Configuration is deduplicated through a multi-level `__include` chain, with platform differentiation contained entirely in each platform's `switches` file (only `@0/reset` differs: `1` for desktop, `0` for mobile)

### Desktop include chain

```text
<user_dir>/rime_ice.custom.yaml                   ← recipe patch_files writes one line
└── __include: others/presets/desktop_rime_ice:/patch
    │                           ← all paths resolve from RIME user data root
    ├── __include: others/presets/desktop_switches:/resets
    │   └── __include: others/presets/common_switches:/resets
    │       + switches/@0/reset: 1                                (desktop override)
    └── speller/algebra:                               ← flat key keeps patch semantics
        └── __include: others/presets/common_rime_ice:/algebra
            │                           ← de-patched intermediate: plain algebra: root
            ├── __include: others/presets/common_algebra:/algebra
            └── __append: (appended derive rules)
```

### Mobile include chain

```text
<user_dir>/rime_ice.custom.yaml                   ← recipe patch_files writes one line
└── __include: others/presets/mobile_rime_ice:/patch
    ├── __include: others/presets/mobile_switches:/resets
    │   └── __include: others/presets/common_switches:/resets
    │       + switches/@0/reset: 0                                (mobile override)
    └── speller/algebra:
        └── __include: others/presets/common_rime_ice:/algebra
            ├── __include: others/presets/common_algebra:/algebra
            └── __append: (appended derive rules)
```

`desktop_rime_ice.yaml` and `mobile_rime_ice.yaml` are structurally identical — only the `switches` reference differs

### T9 chain

```text
<user_dir>/t9.custom.yaml                         ← recipe patch_files writes one line
└── __include: others/presets/mobile_t9:/patch
    ├── __include: others/presets/mobile_switches:/resets
    │   └── __include: others/presets/common_switches:/resets
    │       + switches/@0/reset: 0
    ├── engine/translators/@next:
    │     - table_translator@melt_eng
    └── speller/algebra:
        ├── __include: others/presets/common_algebra:/algebra  (skips rime_ice's appended derive rules)
        └── __append:
              - derive/^(.*)$/\U$1/            (uppercase derive)
              - xform/[ABC]/2/ through [WXYZ]/9/  (9-key mapping)
```

T9 includes `common_algebra` directly (not `common_rime_ice`) because it doesn't need the appended derive rules — it has its own uppercase derive and 9-key xform mappings

### `__append` semantics

`__append` merges list items into the target node's existing list **without deduplication**. In `common_rime_ice.yaml`:

```yaml
algebra:
  __include: others/presets/common_algebra:/algebra
  __append:
    - derive/([aeio])ng$/$1mg/
    - derive/([gkh]|zh|sh)ua$/$1au/
    - derive/^([wghk])ai$/$1ia/
```

RIME first loads `common_algebra:/algebra`, then appends additional rules at the `speller/algebra:` position in the entry point

## Recipe system

### Recipe types

| Recipe                | Rx                           | Role                                   |
| --------------------- | ---------------------------- | -------------------------------------- |
| `desktop.recipe.yaml` | `others/recipes/desktop`     | Patches 4 desktop custom files         |
| `full.recipe.yaml`    | `all` (rewritten by sync.py) | Installs framework + dictionaries      |
| `grammar.recipe.yaml` | `others/recipes/grammar`     | Downloads + patches LMDG grammar model |
| `mobile.recipe.yaml`  | `others/recipes/mobile`      | Patches 3 mobile custom files          |

### Recipe `patch_files` mechanism

`patch_files` does **not** expand or inline includes at install time. It writes a single indirect `__include` line into the root-level custom file:

```yaml
# <user_dir>/rime_ice.custom.yaml  (written by recipe)
patch:
  __include: others/presets/desktop_rime_ice:/patch
```

At RIME load time, this delegates to `others/presets/desktop_rime_ice.yaml`, launching the full modular include chain. Plum merely writes the delegation line — all include resolution happens at runtime in librime

**Important**: `__include` (and `__patch`) are librime-native YAML merge directives parsed by librime's C++ compiler at schema load time. Plum's minimal YAML parser does **not** support `__include` — never use it directly in recipe YAML (it will crash Plum). It is safe inside preset files

### Grammar recipe (parameterized)

`grammar.recipe.yaml` uses `${schema}` argument substitution:

```bash
export plum_legacy=1
export rime_dir="<RIME 用户目录>"
bash rime-install v8040/rime-dew:others/recipes/grammar schema=t9
```

The recipe writes to `${schema:-rime_ice}.custom.yaml`, defaulting to `rime_ice` if no schema is specified. It patches `grammar/` settings directly with flat keys (no `__include` chain)

### Deployment requirements

`full.recipe.yaml` must include `- others/presets/*.*` in `install_files` so all preset files are present in the RIME user directory at runtime. The platform recipes (`desktop.recipe.yaml`, `mobile.recipe.yaml`) need no `install_files` — they only write patch delegations

The recipes use plum v1 YAML format. With plum 2.0, all `rime-install` invocations must export `plum_legacy=1` and set `rime_dir`; the legacy wrapper has a `set -u` bug that breaks `rime_dir` auto-detection
