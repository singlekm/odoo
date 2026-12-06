# Odoo workspace: feature overview

Prepared for [singlekm/odoo](https://github.com/singlekm/odoo), December 5, 2026.

This workspace brings Odoo's application source together with four independently maintained projects through pinned Git submodules. It gives a team one checkout for business applications, documentation, interface development, container recipes, and migration tools. The repositories are collected here; a running deployment and cross-version compatibility still need implementation and validation.

## What each project contributes

| Project | Main features | Workspace role |
| --- | --- | --- |
| **Odoo** | CRM, sales, inventory, purchasing, manufacturing, websites, eCommerce, point of sale, projects, employees, and invoicing | The business application foundation; existing source layout is preserved |
| **Documentation** | Business guides, developer tutorials and reference, local HTML builds, language and version selectors, source docstrings | A reference library that can be built and customized |
| **Owl** | TypeScript components, signals and computed state, XML templates, plugins, asynchronous rendering, playground, developer tools | A separate UI framework source checkout |
| **Docker** | Versioned image recipes, runtime dependencies, database connection configuration, PostgreSQL readiness checks, filestore and extra-addon volumes | Building blocks for repeatable container environments |
| **OpenUpgrade** | Upgrade framework, module migration analysis, and version-specific migration scripts | A community toolkit for planning and testing migrations |

Sources: [Odoo README](https://github.com/odoo/odoo/blob/20.0/README.md), [Documentation README](https://github.com/odoo/documentation/blob/20.0/README.md), [Owl README](https://github.com/odoo/owl/blob/master/README.md), [Dockerfile](https://github.com/odoo/docker/blob/master/20.0/Dockerfile), [Docker entrypoint](https://github.com/odoo/docker/blob/master/20.0/entrypoint.sh), [OpenUpgrade README](https://github.com/OCA/OpenUpgrade/blob/19.0/README.md).

## Version and integration notes

- **Odoo and Documentation:** linked to `20.0`. Available business capabilities depend on installed modules and edition.
- **Owl:** the linked `master` source describes Owl 3 beta. It does not replace the Owl version bundled with Odoo.
- **Docker:** linked to `master`; its supplied 20.0 recipe installs a packaged Odoo build. Running this fork's source requires a custom image or source setup, plus a separate PostgreSQL service.
- **OpenUpgrade:** linked to `19.0`. This checkout does not establish a migration path to Odoo 20.0. Check module coverage and validate custom addons in a test copy.

## Infographic set

[View or download the complete 16:9 PDF](odoo-feature-infographics-16x9.pdf).

Six coordinated graphics use plum, teal, and off-white with large labels and diagrams. The PDF pages are exactly 16:9. Original generated PNGs are 1672 x 941 pixels (near 16:9) and are preserved without cropping or resampling.

1. **Workspace overview** - the five projects and their roles.
2. **Odoo business features** - selling, operations, commerce, delivery, people, and billing.
3. **Documentation features** - learning, development, and publishing workflow.
4. **Owl interface features** - components, state, templates, plugins, and rendering.
5. **Docker container features** - image recipe, application, external database, and storage.
6. **OpenUpgrade migration features** - toolkit components and a validation workflow.

### Odoo workspace — overview

![Odoo workspace — overview](01-workspace-overview.png)

### Odoo — business features

![Odoo — business features](02-odoo-business-features.png)

### Documentation — learning and reference

![Documentation — learning and reference](03-documentation-features.png)

### Owl — interface framework

![Owl — interface framework](04-owl-interface-features.png)

### Docker — container foundations

![Docker — container foundations](05-docker-container-features.png)

### OpenUpgrade — migration toolkit

![OpenUpgrade — migration toolkit](06-openupgrade-migration-features.png)

## Reproduce and reuse

Images were generated with the built-in image generation tool. Exact prompts are saved in `generation-prompts.json`. The PDF embeds the images on 16:9 pages without modifying the originals. This material is an independent workspace overview, not an official product endorsement.

