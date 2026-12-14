# freeCodeCamp's static assets

This document covers how to contribute to the static assets in `build/` and how they reach the CDN. Projects, the curriculum and other sites use these assets.

## Contributing

### Reporting bugs and feature requests

You can report bugs and request features on [freeCodeCamp.org's main repository](https://github.com/freeCodeCamp/freeCodeCamp/issues).

### Developing and making pull requests

The `build/` directory syncs to the R2 bucket `cdn-0` on each push to `main` (`.github/workflows/sync-to-cdn.yml`). A file at `build/<path>` is served at `https://cdn.freecodecamp.org/<path>`.

Make your pull request to the `build/` directory. Include assets that are already compiled, compressed and minified as needed.
