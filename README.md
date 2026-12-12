# Aetheria — production mirror

Live site: https://rnw4512-dev.github.io/Aetheria/

Single source of truth: [majick-studies-assets/app](https://github.com/rnw4512-dev/majick-studies-assets/tree/main/app). Do not develop app features in this mirror. This release is from [upstream 62be800](https://github.com/rnw4512-dev/majick-studies-assets/commit/62be8003259342f81a82088047ac13e847a52b99). The full SHA is recorded in UPSTREAM_COMMIT. The Pages workflow checks every tracked app file against that exact revision, excluding only app/tests/d669-content.test.ts (the frozen legacy source comparison runs upstream). It checks types, unit tests, production build and browser tests before publishing. Update the manifest and README with every release. No learner data or credentials are copied.

Local build (Node 22.12+):

    cd app
    npm ci
    npm run check
    npm test -- --exclude tests/d669-content.test.ts
    npm exec vite build -- --base=/Aetheria/
