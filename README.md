# MPFS Discovery Zephyr Workspace Manifest

This repository is the west manifest for the MPFS Discovery Kit Zephyr
workspace. It creates a reproducible workspace without modifying upstream
Zephyr's `west.yml`.

The manifest pins:

- the Zephyr revision used by the successful validation builds;
- a published out-of-tree MPFS Discovery board revision;
- a published MPFS Discovery HSS payload helper revision;
- every Zephyr module imported by the selected Zephyr revision.

## Why this repository exists

A west workspace contains exactly one manifest repository. The manifest tells
west which Git repositories belong to the workspace, where to clone them, and
which revision of each repository to check out.

Keeping this information here has several advantages:

- upstream Zephyr remains unmodified;
- every engineer obtains the same source revisions;
- board and HSS tooling updates are reviewed as manifest changes;
- CI can recreate the same workspace from one URL;
- application repositories can be added later without changing Zephyr.

## Workspace contents

After `west init` and `west update`, the workspace has this shape:

```text
mpfs-workspace/
|-- .west/
|-- manifest/                         # this repository
|-- zephyr/                           # upstream Zephyr
|-- modules/
|   `-- lib/
|       `-- mpfs_discovery_zephyr_board/
|-- tools/
|   `-- mpfs_discovery_hss_tools/
`-- ...                               # modules imported by Zephyr
```

The workspace root is deliberately not a Git repository. Each project keeps
its own Git history, and west coordinates them through `west.yml`.

## What `west.yml` does

### `remotes`

```yaml
remotes:
  - name: zephyrproject-rtos
    url-base: https://github.com/zephyrproject-rtos
  - name: adiilo
    url-base: https://github.com/Adiilo
```

A remote gives a reusable name to a Git URL prefix. Project entries can then
use `remote: adiilo` instead of repeating the complete URL.

### Zephyr project and `import: true`

```yaml
- name: zephyr
  remote: zephyrproject-rtos
  revision: 96d892e878ba66c2f3c6e8a1f67dac13ab28f3c9
  import: true
```

The full commit SHA pins Zephyr to the revision used by the validation builds.
`import: true` imports the `west.yml` stored at that Zephyr revision. Therefore,
all standard Zephyr modules are cloned at the versions selected by that exact
Zephyr commit.

Without the import, this manifest would need to duplicate and maintain the
entire upstream Zephyr project list.

### MPFS Discovery board project

```yaml
- name: mpfs_discovery_zephyr_board
  remote: adiilo
  revision: 33b8d0e9ddc5872e25e6d28b3348f8fa3b79ca3b
  path: modules/lib/mpfs_discovery_zephyr_board
```

This project provides the out-of-tree board definition. Its
`zephyr/module.yml` contains:

```yaml
name: mpfs_discovery_zephyr_board

build:
  settings:
    board_root: .
```

Because the project is part of the west workspace, Zephyr discovers this
module automatically. The board targets are available without changing
upstream Zephyr or passing a custom board path to CMake.

The `path` value is where west clones the repository relative to the workspace
root. `modules/lib` is a convention; module discovery comes from west and
`zephyr/module.yml`, not from the directory name itself.

### HSS tools project

```yaml
- name: mpfs_discovery_hss_tools
  remote: adiilo
  revision: cdfcf5503171c5cd79d1445b86215d41a7d6b4d9
  path: tools/mpfs_discovery_hss_tools
```

This repository is not a Zephyr module. West can still manage it as a normal
project so the payload helper is installed at a known path and revision.

### `self.path`

```yaml
self:
  path: manifest
```

`self` describes the manifest repository itself. The `path` value tells
`west init` to clone this repository into `<workspace>/manifest`.

## Create the workspace

Install west in a virtual environment:

```bash
mkdir -p ~/microchip_training
cd ~/microchip_training

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install west
```

Initialize the workspace from this manifest repository:

```bash
west init \
  -m https://github.com/Adiilo/mpfs_discovery_workspace_manifest.git \
  --mr main \
  ~/microchip_training/mpfs-workspace
```

Populate it:

```bash
cd ~/microchip_training/mpfs-workspace
west update
west zephyr-export
west packages pip --install
```

Install the SDK required by the pinned Zephyr revision:

```bash
west sdk install
```

## Verify the workspace

```bash
cd ~/microchip_training/mpfs-workspace

west topdir
west list
west boards | grep mpfs_discovery
```

Expected board targets:

```text
mpfs_discovery/polarfire/e51
mpfs_discovery/polarfire/u54
mpfs_discovery/polarfire/u54/smp
```

## Build a Zephyr sample

Run the build from the workspace root:

```bash
west build -p always \
  -b mpfs_discovery/polarfire/u54 \
  -d build/hello_world \
  zephyr/samples/hello_world
```

The output ELF is:

```text
build/hello_world/zephyr/zephyr.elf
```

## Generate an HSS payload

The official `hss-payload-generator` executable is still a separate host tool.
Once it is installed, run:

```bash
python3 tools/mpfs_discovery_hss_tools/mpfs_discovery_hss_payload.py \
  --variant u54 \
  --elf build/hello_world/zephyr/zephyr.elf \
  --output build/hello_world/zephyr/mpfs_discovery_hello_world_u54_hss.bin \
  --yaml-out build/hello_world/zephyr/mpfs_discovery_hello_world_u54_hss.yaml \
  --hss-payload-generator /path/to/hss-payload-generator
```

`--hss-payload-generator` must point to the executable file, not its parent
directory.

## Add an application repository

Add another project under `projects`:

```yaml
- name: mpfs_discovery_apps
  remote: adiilo
  revision: <PINNED_COMMIT_OR_TAG>
  path: applications/mpfs_discovery_apps
```

After committing and pulling the manifest change:

```bash
west update

west build -p always \
  -b mpfs_discovery/polarfire/u54 \
  -d build/my_app \
  applications/mpfs_discovery_apps/my_app
```

For a single application, the application repository itself can also be the
manifest repository. A dedicated manifest repository is preferable here
because this workspace is intended to support multiple applications and tools.

## Update a pinned revision

Use this workflow:

1. Test the new revision in a development workspace.
2. Replace the relevant SHA in `west.yml`.
3. Commit the manifest change with the validation result.
4. Other users update the manifest repository and run `west update`.

Example for an existing workspace:

```bash
git -C manifest pull --ff-only
west update
```

Do not replace pinned SHAs with `main` in a release or training tag. A branch
name moves and no longer guarantees a reproducible workspace.

Before creating the first release tag of this manifest, run the documented
`hello_world`, `blinky`, `button`, and `smp_pi` validation sequence from a
fresh workspace. The Zephyr SHA comes from the successful original builds;
the board and HSS tool SHAs were the published `main` revisions when this
manifest was created.

## Local manifest development

Before this repository is published, initialize a workspace from a local clone:

```bash
mkdir -p ~/microchip_training/mpfs-workspace
git clone /path/to/mpfs_discovery_workspace_manifest \
  ~/microchip_training/mpfs-workspace/manifest

west init -l ~/microchip_training/mpfs-workspace/manifest
cd ~/microchip_training/mpfs-workspace
west update
```

`west init -l` creates `.west` next to the local manifest repository, which is
why the clone is placed inside the intended workspace first. The manifest
checkout remains under normal Git control; west does not modify its branch
after initialization.

## References

- [Zephyr west workspace topologies](https://docs.zephyrproject.org/latest/develop/west/workspaces.html)
- [Zephyr west manifest documentation](https://docs.zephyrproject.org/latest/develop/west/manifest.html)
- [MPFS Discovery Zephyr board](https://github.com/Adiilo/mpfs_discovery_zephyr_board)
- [MPFS Discovery HSS tools](https://github.com/Adiilo/mpfs_discovery_hss_tools)
