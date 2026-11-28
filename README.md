# Aetheria

The D669 study app for the separate GitHub Pages project site at
`https://rnw4512-dev.github.io/Aetheria/`.

This snapshot is from `rnw4512-dev/majick-studies-assets` commit `6932b6c`.
The upstream foundation check verifies generated D669 data against the frozen
legacy sources. This deployment repository contains the rebuilt app and its
generated content only.

To build with the Pages asset base, run these commands in `app/` with Node 22.12 or later:

    npm ci
    npm run check
    npm test -- --exclude tests/d669-content.test.ts
    npm exec vite build -- --base=/Aetheria/
