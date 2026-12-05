# Odoo workspace

This repository keeps the existing Odoo 20.0 source layout. The `odoo/` directory is Odoo's Python package; the full application also uses the other files and directories at the repository root.

Supporting projects are pinned Git submodules backed by forks owned by singlekm:

| Folder | Fork | Upstream | Tracking branch |
| --- | --- | --- | --- |
| `documentation/` | [singlekm/documentation](https://github.com/singlekm/documentation) | [odoo/documentation](https://github.com/odoo/documentation) | `20.0` |
| `owl/` | [singlekm/owl](https://github.com/singlekm/owl) | [odoo/owl](https://github.com/odoo/owl) | `master` |
| `docker/` | [singlekm/docker](https://github.com/singlekm/docker) | [odoo/docker](https://github.com/odoo/docker) | `master` |
| `OpenUpgrade/` | [singlekm/OpenUpgrade](https://github.com/singlekm/OpenUpgrade) | [OCA/OpenUpgrade](https://github.com/OCA/OpenUpgrade) | `19.0` |

## Clone with all folders

```sh
git clone --recurse-submodules https://github.com/singlekm/odoo.git
```

For an existing checkout:

```sh
git submodule update --init --recursive
```

Each submodule is pinned to a specific commit. The branch settings in `.gitmodules` select the branch when deliberately updating with `git submodule update --remote`; ordinary initialization uses the pinned commits. Sync a fork with its upstream before choosing and committing a newer submodule revision.

These folders collect source repositories and do not configure a running deployment. OpenUpgrade is pinned to its upstream 19.0 branch and is not an Odoo 20.0 migration path. Owl uses its upstream master branch (currently Owl 3 beta); this does not replace the Owl version bundled with Odoo.
