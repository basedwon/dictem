# Reviewed sense annotations

Look up additional IPTC annotations for individual senses. These records supplement the compact dictionary and do not replace the fitted document classifiers.

## Use the data

This workspace describes an optional Dictem data file. Get the matching `sense-iptc-annotation-v3.rom` from the distribution assets. Verify the byte count and SHA256 digest against the release manifest, then mount the file at `dist/optional/sense-iptc-annotation-v3.rom` relative to the deployed Dictem package. For browser use, serve the unchanged bytes with range support.

The generated workspace contains `dist/asset.json` with the filename, expected digest and compatibility information. Keep the file paired with the declared Dictem release. See [the core API](../dictem/README.md) for usage.
