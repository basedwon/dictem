# Dictem

> **A symbolic companion to local embeddings.**

Explore English words, senses and categories locally. Dictem works with Emlet embeddings for nearest-word lookup and text classification. The compact dictionary, assessments, legacy IPTC classifier and fitted XS heads come with the core package. Larger classifier banks and richer dictionary records are optional.

## Features

- Words, senses and compact numeric assessments
- Nearest-word lookup from Emlet vectors
- Local text classification and optional richer data
- Independent library and CLI

## Start here

Install the core and SDK in your application.

```sh
npm install dictem emlet
```

See [the core package](packages/dictem/README.md) for working examples of vector-to-word lookup, reading a sense, tagging text and using the CLI. Use Node.js 20.3 or later for the Emlet integration.

## Workspace

| Directory | Contents |
| --- | --- |
| [dictem](packages/dictem/README.md) | Public API, CLI, dictionary and bundled XS classifiers |
| [classifiers-md](packages/classifiers-md/README.md) | Fitted classifiers for the MD text model |
| [classifiers-lg](packages/classifiers-lg/README.md) | Fitted classifiers for the LG text model |
| [dictionary-details](packages/dictionary-details/README.md) | Additional sense records for indexed lookups |
| [sense-iptc](packages/sense-iptc/README.md) | Reviewed sense-to-IPTC annotations |

These data directories describe optional binary downloads. They are private workspace packages without a public npm installation requirement. Use the matching release manifest to check each filename, size, model revision and SHA256 digest. Never substitute another tier's classifiers.

## Deployment

Keep generated assets out of Git. In a deployed application, mount any selected ROMs beside the Dictem runtime under `dist/optional/`. For browsers, preserve these relative paths and support byte ranges. Keep the original dictionary and matching vocabulary together. Dictem never downloads extra banks automatically.

The [core package guide](packages/dictem/README.md#independent-data-downloads) describes the planned GitHub release download and verified mount workflow.

The workspace root coordinates the packages. Install the packaged runtime to use Dictem. Source and model distribution terms are listed separately in the package notices.
