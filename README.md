# CJS vs ESM — Node.js

A simple Node.js project demonstrating the difference between CommonJS (CJS) and ECMAScript Modules (ESM).

## CJS

Uses:

- `require()`
- `module.exports`

Run:

```bash
node cjs/app.js
```

## ESM

Uses:

- `import`
- `export`

Run:

```bash
node esm/app.js
```

## Quick Difference

| CJS                         | ESM                       |
| --------------------------- | ------------------------- |
| `require()`                 | `import`                  |
| `module.exports`            | `export`                  |
| Traditional Node.js modules | Modern JavaScript modules |

## Example

CJS:

```js
const { add } = require("./math");
```

ESM:

```js
import { add } from "./math.js";
```

For ESM , put "type": "module" in package.json

### Learning Goal

Understand how modules work in Node.js and the basic difference between CJS and ESM.
