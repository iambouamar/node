# Node.js Module.Exports vs Exports Cheatsheet

Based on [Node.js Tutorial - 15 - Module.Exports vs Exports](https://www.youtube.com/watch?v=ghUIlSNRru0&list=PLC3y8-rFHvwh8shCMHFA5kWxD9PaPwxaY&index=15).

## 1. The Relationship
`exports` is simply a reference (shorthand) to `module.exports`.

```javascript
// This is what happens under the hood
const module = { exports: {} };
const exports = module.exports;
```

## 2. When to use which?

### Use `exports.property`
You can use the shorthand when attaching properties to the export object.

**math.js**
```javascript
exports.add = (a, b) => a + b;
```

### Use `module.exports`
You **MUST** use `module.exports` if you want to export a single function, class, or object by reassigning it.

**math.js**
```javascript
const add = (a, b) => a + b;
module.exports = add; // Correct
```

## 3. The common mistake
If you reassign `exports`, you break the reference to `module.exports`. Since Node.js returns `module.exports` at the end of the module, your changes to `exports` will be ignored.

**math.js** (❌ WRONG)
```javascript
const add = (a, b) => a + b;
exports = add; // This just changes the local variable 'exports', not module.exports!
```

**index.js**
```javascript
const add = require('./math');
console.log(add(2, 3)); // Error: add is not a function
```

## Summary
- `module.exports` is the actual object that gets returned by `require`.
- `exports` is just a pointer to `module.exports`.
- Never reassign `exports`. If you need to export a single item, use `module.exports = item`.
