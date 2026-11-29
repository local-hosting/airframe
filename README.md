# `@local-hosting/airframe`

CompactFrame codecs: encode/decode frames, expand codes ↔ ids via a shared symbol table. Typical stack: `local-ai → composer → airframe`.

The full table syncs on the **fat** pipe. Thin frames carry a **content fingerprint tip** + codes.

**`@local-hosting/airlink` is optional** for this package: the default entry and `./core` are codecs only and install without airlink. For wire budgets + encode preference, add airlink and import **`@local-hosting/airframe/link`** (`planFrame`, `forLink`, `preferEncodeFor`, `encodeThinFrame`).

## Browser demo

From this repo: `yarn dev` (wire notebook demo).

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
// optional — requires `@local-hosting/airlink` alongside airframe:
import { planFrame, forLink } from '@local-hosting/airframe/link'
```

`@local-hosting/airframe` and `@local-hosting/airframe/core` resolve to the same `core` module.

## Commands

```bash
yarn typecheck
yarn test
yarn build
yarn dev
```