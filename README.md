# Germplasm.NET tools

A static [FAIR Data Point](https://specs.fairdatapoint.org/) published from this repository and browsable at **<https://germplasm-net.github.io/germplasm-net-tools/>**.

It describes the functions of the [Germplasm.NET](https://github.com/wilkinsonlab/germplasm.net) server, which people, the FLAIR-GG Virtual Platform and AI agents use to answer questions about plant genetic resources. Each function is a data service in its own right, one `dcat:DataService` in [`fdp/catalogs/catalog.ttl`](fdp/catalogs/catalog.ttl), with:

- its own `dcterms:type`, a class of the [FLAIR-GG Application Ontology](https://w3id.org/flair-gg-app/flair-gg-application-ontology.owl) under `MCP_tool`;
- its own `dcat:endpointURL`, a plain web address (`GET` with query parameters);
- its own OpenAPI document as `dcat:endpointDescription`, in [`fdp/openapi/`](fdp/openapi/);
- `flair:mcpServer` and `flair:mcpToolName`, saying how AI agents reach the same function through MCP.

Functions that save files answer with a dated snapshot: share its key or files, not the address that produced it.

The OpenAPI documents are generated from the server's own tool definitions. After a release that changes a tool, regenerate them from the germplasm.net repository and commit them here:

```bash
cd germplasm.net/mcp && bundle exec ruby bin/write_tool_openapi.rb ../../germplasm-net-tools/fdp/openapi
```

A new tool also needs a new class in the application ontology and a new record here.

## Make it yours

- **`fdp.config.json`** holds the name, headline, description, maintainer and IRIs, and the house style under `theme`: colours, fonts, corners, logo and extra links.
- **`assets/house-style.css`** is your own CSS. It loads last, so it can change anything the theme does not cover.
- **`fdp/`** holds the catalogs. The example catalog can be replaced; add sources with the [issue form](../../issues/new?template=add-data-source.yml) or see [CONTRIBUTING.md](CONTRIBUTING.md).
- **`assets/logo.svg`** is the logo, used in the site and as the favicon (PNG, JPEG or WebP also work; set `theme.logo`).

## How it works

- **Deploys:** GitHub Pages deploys on every push to `main`. The FAIR assessment runs weekly and after deploys; the results are on the site under *FAIR tests*.
- **IRIs:** all IRIs start with `https://germplasm-net.github.io/germplasm-net-tools/fdp/`. For persistent identifiers, register a w3id and run `scripts/set-base.sh https://w3id.org/<your-id>/`.
- **More ecosystems:** see the others, or start another one, at <https://fdp.semscape.org/ecosystems/>.
- **Engine:** the engine (scripts, viewer and workflows, listed in [`.fdp-engine`](.fdp-engine)) comes from the [FDP ecosystem template](https://github.com/LeanFDP/fdp-ecosystem-template), created by
  Andra Waagmeester. The template's authors are credited for the engine; the records in `fdp/` are published
  by this FDP's maintainers, and `fdp/index/contributors.ttl` lists only those who worked on them. Get improvements with *Actions → Update engine*, or run `scripts/update-engine.sh`.
