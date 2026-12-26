# Fitted LG classifiers

Use with the matching 768-dimensional `@emlet/text-lg` model for fitted IPTC, Nova and sector tagging. A matching vector length alone does not establish compatibility.

## Use the data

This workspace describes an optional Dictem data file. Get the matching `classifiers-lg.rom` from the distribution assets. Verify the byte count and SHA256 digest against the release manifest, then mount the file at `dist/optional/classifiers-lg.rom` relative to the deployed Dictem package. For browser use, serve the unchanged bytes with range support.

The generated workspace contains `dist/asset.json` with the filename, expected digest and compatibility information. Keep the file paired with the declared Dictem release. See [the core API](../dictem/README.md) for usage.
