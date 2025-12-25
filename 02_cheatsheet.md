# Node.js Module Exports Cheatsheet

Based on [Node.js Tutorial - 10 - Module Exports](https://www.youtube.com/watch?v=hvOrwICaEJY).

## 1. The `exports` Shortcut
In the previous tutorial, we used `module.exports` to export functions. Node.js provides a shorthand variable called `exports`.

`exports` references the same object as `module.exports`.

### Example: Using `exports`
**math.js**
```javascript
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

// Instead of module.exports.add = add;
exports.add = add;
exports.subtract = subtract;
```

**index.js**
```javascript
const math = require('./math');
console.log(math.add(2, 3)); // Output: 5
```

## 2. The Trap: Reassigning `exports`
While you can attach properties to `exports`, you **cannot** reassign the `exports` variable itself.

### ❌ Incorrect Way
**math.js**
```javascript
const add = (a, b) => a + b;

// This breaks the link reference to module.exports
exports = add; 
```

**index.js**
```javascript
const add = require('./math');
console.log(add(2, 3)); // Error: add is not a function (it returns an empty object {})
```

### ✅ Correct Way (if exporting a single function)
You must use `module.exports` directly if you want to export a single function or replace the entire object.

**math.js**
```javascript
const add = (a, b) => a + b;

module.exports = add;
```

## 3. Why does this happen?
Under the hood, Node.js wraps the module code roughly like this:

```javascript
const module = { exports: {} };
let exports = module.exports; // 'exports' references the object

// ... Your code runs here ...

return module.exports; // Only module.exports is returned!
```

- If you do `exports.a = 1`, you are modifying the object that `module.exports` also points to. (Works!)
- If you do `exports = { a: 1 }`, you are changing what the variable `exports` points to, but `module.exports` still points to the original empty object. (Fails!)

## Summary
1.  **Use `module.exports`** when you want to export a single class, function, or replace the whole export object.
2.  **Use `exports`** (optional) only as a shorthand to attach multiple properties (`exports.a = ...`, `exports.b = ...`).
3.  **When in doubt**, just use `module.exports`. It always works.
