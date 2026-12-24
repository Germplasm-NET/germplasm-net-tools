# Germplasm Net Tools

A static [FAIR Data Point](https://specs.fairdatapoint.org/) published from this repository and browsable at **<https://germplasm-net.github.io/germplasm-net-tools/>**.

Each catalog describes one resource and every way to obtain it: portals, APIs, SPARQL endpoints, bulk files, cloud buckets and copies in aggregators. Each way is typed with an access method and comes with a "How to get it" recipe.

## Make it yours

- **`fdp.config.json`** holds the name, headline, description, maintainer and IRIs, and the house style under `theme`: colours, fonts, corners, logo and extra links.
- **`assets/house-style.css`** is your own CSS. It loads last, so it can change anything the theme does not cover.
- **`fdp/`** holds the catalogs. The example catalog can be replaced; add sources with the [issue form](../../issues/new?template=add-data-source.yml) or see [CONTRIBUTING.md](CONTRIBUTING.md).
- **`assets/logo.svg`** is the logo, used in the site and as the favicon (PNG, JPEG or WebP also work; set `theme.logo`).

## How it works

- **Deploys:** GitHub Pages deploys on every push to `main`. The FAIR assessment runs weekly and after deploys; the results are on the site under *FAIR tests*.
- **IRIs:** all IRIs start with `https://raw.githubusercontent.com/Germplasm-NET/germplasm-net-tools/main/fdp/`. For persistent identifiers, register a w3id and run `scripts/set-base.sh https://w3id.org/<your-id>/`.
- **More ecosystems:** see the others, or start another one, at <https://fdp.semscape.org/ecosystems/>.
- **Engine:** the engine (scripts, viewer and workflows, listed in [`.fdp-engine`](.fdp-engine)) comes from the [FDP ecosystem template](https://github.com/LeanFDP/fdp-ecosystem-template). Get improvements with *Actions → Update engine*, or run `scripts/update-engine.sh`.
