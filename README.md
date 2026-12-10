# TUNO update files

This folder contains only the public update page, version manifest, and desktop installers. It does not contain TUNO's application source code.

The desktop apps check the public `version.json` in the `main` branch of `jun4624jun-coder/TUNO-Updates`. To publish an update:

1. Add the new installer to this folder.
2. Update `version.json` with the new version and matching installer path.
3. Update the download link and version shown by `index.html`.
4. Commit and push the update files to the public repository.

The manifest is fetched through GitHub's public Contents API. The version and installer files therefore need to remain publicly accessible.
