# zep-site

Static build of the Zep landing + docs site. Deployed to GitHub Pages at
**https://zenku-app.github.io/zep-site/**.

This repo is a **projection**. Don't edit files here — they're overwritten on
every push from the private `zep-source` repo's `deploy-docs` workflow.

Source of truth for content lives in `zep-source/docs/`. Changes there (on
`main`, paths under `docs/**`) trigger a rebuild + force-push here.
