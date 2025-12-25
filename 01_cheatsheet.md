# Node.js Local Modules Cheatsheet

Based on [Node.js Tutorial - 9 - Local Modules](https://www.youtube.com/watch?v=4gWoKrwGui4).

## 1. What are Local Modules?
Local modules are modules that you create yourself in your application to organize code. They are distinct from:
- **Core Modules**: Built-in modules like `fs`, `http`, `path`.
- **Third-party Modules**: Installed via npm (e.g., `express`, `lodash`).

In Node.js, **every file is a module**. Variables and functions defined in a file are scoped to that file (private) unless explicitly exported.

## 2. Creating and Exporting a Module
To make code available to other files, you use the `module.exports` object.

### Example: `add.js`
```javascript
const add = (a, b) => {
  return a + b;
};

// Export the function so other files can use it
module.exports = add;
```

## 3. Importing a Module
To use a local module, use the `require()` function with the **relative path** to the file.

### Example: `index.js`
```javascript
// Import the add function from add.js
// The './' indicates the file is in the current directory
const add = require('./add'); 

const sum = add(1, 2);
console.log(sum); // Output: 3
```

> **Note**: You can omit the `.js` extension. Node.js infers it automatically (e.g., `require('./add')`).

## 4. Module Scope (Isolation)
Node.js wraps every module in an IIFE (Immediately Invoked Function Expression) before execution. This provides private scope for variables.

```javascript
(function(exports, require, module, __filename, __dirname) {
  // Your code lives here
})();
```
This is why defining a variable `const x = 10` in one file doesn't conflict with `const x = 5` in another file.

## 5. Exporting Multiple Items
You can export an object containing multiple functions or values.

### Example: `math.js`
```javascript
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

// Option 1: Exporting an object
module.exports = {
  add,
  subtract
};

// Option 2: Attaching directly to module.exports
// module.exports.add = add;
// module.exports.subtract = subtract;
```

### Usage in `index.js`
```javascript
const math = require('./math');

console.log(math.add(2, 3));      // 5
console.log(math.subtract(5, 2)); // 3

// Destructuring allows cleaner imports
const { add, subtract } = require('./math');
console.log(add(2, 3));
```

## Summary
- **Encapsulation**: Code is private to the file by default.
- **Export**: Use `module.exports = ...` to expose functionality.
- **Import**: Use `const value = require('./path-to-file')` to load it.
