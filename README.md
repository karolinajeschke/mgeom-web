# mgeom-web

Website for MGEOM (mgeom.cz), rebuilt from the Webflow site.

The website (deploy only these):

- `index.html`: homepage
- `subpages/`: project detail pages linked from "Realizované projekty"
- `css/style.css`: the one stylesheet every page links to
- `images/`: photos, plans, icons and logos (local copies, nothing loads from Webflow)

Not used on the website (`data/not-used/`, exclude it when zipping for the client):

- `data/not-used/images/`: photos not referenced by any page
- `data/not-used/docs/handoff.md`: what changed, how to preview, what is left before launch
- `data/not-used/docs/evaluation.md`, `data/not-used/docs/hodnoceni-webu.md`: evaluation of the old site and the new build
- `data/not-used/docs/mgeom-hodnoceni-webu.pdf`, `data/not-used/docs/mgeom-evaluation-infographic.pdf`: the same for the client
- `data/not-used/docs/12_materials/`: source plans and PDFs from the client

`.pages.yml` and `data/site.yml` are the Pages CMS configuration and stay where they are.
