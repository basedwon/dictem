# Dictem

> **A symbolic companion to local embeddings.**

Look up words and senses, find nearby words from an embedding, and classify English text locally. Dictem shares Emlet's vocabulary and active vectors. Applications can use the same model session for lookup, analysis and tagging.

## Features

- Local word and sense lookup using an indexed vocabulary
- Vector-to-word retrieval using Emlet’s existing model vectors
- Compact numeric assessments and optional extended dictionary records
- IPTC, Nova and sector classification with tier-matched fitted heads
- Standalone CLI and optional classifier banks
- No duplicate embedding bank or required inference service

## Installation

```sh
npm install dictem emlet
```

## Go from a vector to a dictionary entry

Run the example on Node.js 20.3+ with a compatible Emlet SDK. The small candidate list keeps this lookup fast.

```js
const { Emlet } = require('emlet')
const { openDictemDictionary } = require('dictem')

async function main() {
  const session = await Emlet.create({ offline: true })
  try {
    const vocabulary = session.text.vocabulary()
    const dictionary = await openDictemDictionary({ vocabulary })
    try {
      const [word] = await dictionary.lookup('bank')
      const sense = await dictionary.getSense(word.senseIds[0])
      const vector = session.text.embed('bank')
      const candidates = ['bank', 'river', 'loan'].flatMap(text =>
        vocabulary.find(text).map(entry => entry.row))
      const matches = await dictionary.nearest(session.text, vector, {
        candidates, limit: 3
      })
      console.log(sense.id, matches[0].records[0].id)
    } finally {
      await dictionary.dispose()
    }
  } finally {
    await session.dispose()
  }
}

main().catch(console.error)
```

Omit `candidates` for a full vocabulary scan. Large searches can take time, especially with MD. Use `signal` to cancel. A nearest word is a similarity result, not a prediction of the next word.

## Tag text

```js
const { Emlet } = require('emlet')
const { openTierIptcTagger } = require('dictem')

async function main() {
  const session = await Emlet.create({ offline: true })
  try {
    const tagger = await openTierIptcTagger({
      model: session.text, head: 'fitted'
    })
    try {
      const result = await tagger.tagText('The bank approved a mortgage.', {
        language: 'en', limit: 5
      })
      console.log(result.ranked)
    } finally {
      await tagger.dispose()
    }
  } finally {
    await session.dispose()
  }
}

main().catch(console.error)
```

Use `openNovaTagger` and `openSectorTagger` for the other fitted heads. Treat the scores as ranking signals. Short inputs, ambiguous words and rare categories can yield misleading matches. The legacy IPTC baseline and fitted classifiers use different representations.

## Optional data

The dictionary, compact assessments, baseline IPTC assets and fitted XS bank are included. Dictem does not download optional banks automatically. Supply matching files under `dist/optional/` or serve them at the equivalent URL beside the browser module.

| File | Purpose |
| --- | --- |
| `classifiers-md.rom` | Fitted heads for `@emlet/text-md` |
| `classifiers-lg.rom` | Fitted heads for `@emlet/text-lg` |
| `dictionary-details.rom` | Additional indexed sense details |
| `sense-iptc-annotation-v3.rom` | Reviewed sense annotations |

The selected classifier and Emlet model must match. A different size is never substituted. Keep optional mounts in your deployment process so reinstalls can restore them.

## Independent data downloads

After the matching release is published, download its optional files from the Dictem GitHub release and verify/mount them beside the installed runtime:

```sh
gh release download v0.1.0 --repo basedwon/dictem --dir ./dictem-assets
node ./dictem-assets/mount-release.cjs ./dictem-assets/release-assets.json ./node_modules/dictem/dist
```

The helper checks SHA-256 and byte length before mounting the four files under `optional/`. It never substitutes a bank from another revision. The npm package contains the default dictionary and XS classifiers independently.

## Other entry points

Run `npx --no-install dictem --help` for the installed CLI. The standalone package targets Node.js 18+. The Emlet integration requires Node.js 20.3+. Loader and Gist are optional peers.

In a browser, map `dictem` to `dist/browser.mjs` and use `openBrowserOperationalDictionary({ vocabulary })` with the active Emlet vocabulary. Preserve the full runtime tree. Serve binary ROMs unmodified with HTTP range support, accurate `206` responses and exposed range headers. WebCrypto and dynamic function construction are required.

See `dist/DISTRIBUTION-NOTICES.md` for component and data restrictions.

## License

Original code: [Emlet License v1.0](dist/LICENSE). Third-party material retains its individual terms; see the distribution notices in dist.
