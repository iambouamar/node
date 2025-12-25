# Node.js Importing JSON and Watch Mode Cheatsheet

Based on [Node.js Tutorial - 17 - Importing JSON and Watch Mode](https://www.youtube.com/watch?v=ghUIlSNRru0&list=PLC3y8-rFHvwh8shCMHFA5kWxD9PaPwxaY&index=17).

## 1. Importing JSON Files
Node.js allows you to import JSON files directly. When you do this, Node.js automatically parses the JSON string into a JavaScript object.

### CommonJS (`require`)
```javascript
const data = require('./data.json');
console.log(data.name);
```

### ES Modules (`import`)
In ESM, you must provide the **import assertion** (or attribute in newer versions).
```javascript
import data from './data.json' assert { type: 'json' };
console.log(data.name);
```

## 2. Watch Mode (`--watch`)
Node.js recently introduced a built-in watch mode that automatically restarts the process when a file is changed. This replaces the need for third-party tools like `nodemon` for simple use cases.

### How to use
Run your script with the `--watch` flag:
```bash
node --watch index.js
```

### Key Features
- **Automatic Restart**: Detects changes in the entry file and any required/imported modules.
- **Built-in**: No need to install extra packages.
- **Availability**: Stable in Node.js v20.x and v22.x+.

## 3. Comparison with Nodemon

| Feature | Built-in `--watch` | Nodemon |
| :--- | :--- | :--- |
| **Installation** | Not needed (Built-in) | `npm install -g nodemon` |
| **Configuration** | Limited | Extensive (`nodemon.json`) |
| **Legacy Support** | Only Node.js 18.11+ | All Node.js versions |
| **Execution** | `node --watch index.js` | `nodemon index.js` |

## Summary
- **JSON**: Easily import and parse configuration or data files directly.
- **Watch Mode**: Use `--watch` during development to save time by not manually restarting the server.
