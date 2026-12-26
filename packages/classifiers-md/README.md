# Fitted MD classifiers

Use with the matching 768-dimensional `@emlet/text-md` model for fitted IPTC, Nova and sector tagging. The LG model uses a different vector space and bank.

## Use the data

This workspace describes an optional Dictem data file. Get the matching `classifiers-md.rom` from the distribution assets. Verify the byte count and SHA256 digest against the release manifest, then mount the file at `dist/optional/classifiers-md.rom` relative to the deployed Dictem package. For browser use, serve the unchanged bytes with range support.

The generated workspace contains `dist/asset.json` with the filename, expected digest and compatibility information. Keep the file paired with the declared Dictem release. See [the core API](../dictem/README.md) for usage.
