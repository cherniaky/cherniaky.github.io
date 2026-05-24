The source code for https://cherniaky.github.io/.

This repository keeps the same custom static blog engine structure as
`frantic/frantic.github.io`, but the content directories are intentionally
empty.

## Build

```bash
./scripts/build
```

Output is written to `_build/`.

## Develop

```bash
node scripts/make.js --dev
```

The dev server runs at `http://localhost:9099/`.
