# Node.js Import Export Patterns Cheatsheet

Based on [Node.js Tutorial - 14 - Import Export Patterns](https://www.youtube.com/watch?v=F_GmxjP80so).

## Overview
There are multiple ways to export and import code in Node.js. Here are the 5 most common patterns used in CommonJS.

## Pattern 1: Direct Assignment (Function/Class)
Overwrite `module.exports` completely. Best for exporting a single thing.

**math.js**
```javascript
const add = (a, b) => a + b;
module.exports = add;
```
**index.js**
```javascript
const add = require('./math');
console.log(add(2, 3));
```

## Pattern 2: Exporting an Object Literal
Define an object and export it.

**math.js**
```javascript
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

module.exports = {
  add,
  subtract
};
```
**index.js**
```javascript
const math = require('./math');
console.log(math.add(2, 3));

// Or Destructuring
const { add, subtract } = require('./math');
```

## Pattern 3: Attaching Properties to `module.exports`
Build the export object property by property.

**math.js**
```javascript
module.exports.add = (a, b) => a + b;
module.exports.subtract = (a, b) => a - b;
```
**index.js**
```javascript
const math = require('./math');
console.log(math.add(2, 3));
```

## Pattern 4: Using the `exports` Shortcut
Same as Pattern 3, but using the `exports` variable.

**math.js**
```javascript
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
```
**index.js**
```javascript
const math = require('./math');
console.log(math.add(2, 3));
```
> **Warning**: Never do `exports = ...` (assignment) as it breaks the reference to `module.exports`.

## Pattern 5: Named Exports (Hybrid)
You can define functions first and then export them, or export inline.

**math.js**
```javascript
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
```

## Summary
- **Single Function/Class**: Use `module.exports = value`.
- **Multiple Functions**: Use `module.exports = { ... }` or `exports.prop = ...`.
- Consistency is key. Stick to one pattern per project if possible.
