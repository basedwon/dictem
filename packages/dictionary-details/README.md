# Dictionary details

Load additional sense details on demand. The compact dictionary remains sufficient for basic word lookup, numeric assessments and vocabulary alignment.

## Use the data

This workspace describes an optional Dictem data file. Get the matching `dictionary-details.rom` from the distribution assets. Verify the byte count and SHA256 digest against the release manifest, then mount the file at `dist/optional/dictionary-details.rom` relative to the deployed Dictem package. For browser use, serve the unchanged bytes with range support.

The generated workspace contains `dist/asset.json` with the filename, expected digest and compatibility information. Keep the file paired with the declared Dictem release. See [the core API](../dictem/README.md) for usage.
