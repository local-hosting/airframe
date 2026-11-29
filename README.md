# `@local-hosting/airframe`

**Repo:** [local-hosting/airframe](https://github.com/local-hosting/airframe)

CompactFrame codecs: encode/decode frames, expand codes ↔ ids via a shared symbol table. Grammar-only — lexicon and rules live in **`@local-hosting/composer`**.

```
your-app → composer → airframe
          optional: ai-local (neural compose upstream of composer)
```

The full table syncs on the **fat** pipe. Thin frames carry a **content fingerprint tip** + codes.

**`@local-hosting/airlink` is an optional peer** for `./link` (wire budgets, encode preference, bearer planning). Default entry and `./core` are codecs only.

## Browser demo

From this repo:

```bash
yarn install
yarn dev
```

## Usage

```ts
import {
  createVocabSnapshot,
  createVocabStore,
  expandWithStore,
  intentToCompact,
} from '@local-hosting/airframe'
```

```ts
// optional — add `@local-hosting/airlink` for link planning:
import { planFrame, forLink } from '@local-hosting/airframe/link'
```

`@local-hosting/airframe` and `@local-hosting/airframe/core` resolve to the same `core` module.

## Commands

```bash
yarn ci
yarn dev
```