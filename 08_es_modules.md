# Node.js ES Modules Cheatsheet

Based on [Node.js Tutorial - 16 - ES Modules](https://www.youtube.com/watch?v=ghUIlSNRru0&list=PLC3y8-rFHvwh8shCMHFA5kWxD9PaPwxaY&index=16).

## 1. What are ES Modules (ESM)?
ES Modules are the official standard module system for JavaScript. Node.js historically used **CommonJS** (`require`), but now fully supports ES Modules (`import/export`).

## 2. Enabling ES Modules
By default, Node.js treats files as CommonJS. To use ESM, you have two options:

### Option A: Use `.mjs` extension
Rename your file from `index.js` to `index.mjs`.

### Option B: `package.json`
Add `"type": "module"` to your `package.json`.
```json
{
  "name": "my-app",
  "type": "module"
}
```

## 3. Exporting in ESM

### Named Exports
```javascript
// math.mjs
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

### Default Exports
```javascript
// hero.mjs
const superHero = "Batman";
export default superHero;
```

## 4. Importing in ESM
You must specify the **file extension** when importing local files.

```javascript
// main.mjs
import { add, subtract } from './math.mjs';
import superHero from './hero.mjs';

console.log(add(2, 3));
console.log(superHero);
```

## 5. Key Differences from CommonJS
1.  **Syntax**: `import/export` instead of `require/module.exports`.
2.  **Top-level await**: You can use `await` outside of async functions in modules.
3.  **Missing Globals**: `__dirname` and `__filename` are **not available** in ESM. You have to reconstruct them if needed:

```javascript
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

## Summary
- ESM is the modern standard.
- Use `"type": "module"` to enable it.
- Always include file extensions in imports (e.g., `./file.js`).
