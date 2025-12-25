# Node.js Module Wrapper Cheatsheet

Based on [Node.js Tutorial - 12 - Module Wrapper](https://www.youtube.com/watch?v=ce90lLhDI_Y).

## 1. What is the Module Wrapper?
Before Node.js executes a module, it wraps the code in a function wrapper. This is what provides the module with its own scope and the various variables like `require`, `module`, etc.

## 2. The Wrapper Structure
The actual wrapper looks like this:

```javascript
(function (exports, require, module, __filename, __dirname) {
    const superHero = "Batman";
    console.log(superHero);
});
```

Because of this wrapper:
1.  **Scope is Kept Local**: The `superHero` variable above is local to the module and doesn't pollute the global namespace.
2.  **Globals are Provided**: Variables that look like globals (like `__filename`) are actually just function parameters passed into this wrapper.

## 3. The 5 Parameters Explained

| Parameter | Purpose |
| :--- | :--- |
| `exports` | A reference to `module.exports`. Used for shorthand exports. |
| `require` | Used to import modules. |
| `module` | Refers to the current module. `module.exports` is the most used property. |
| `__filename` | The absolute path to the current file. |
| `__dirname` | The absolute path to the current directory. |

## 4. Visualizing the Wrapper
You can visualize this by creating two files:

**batman.js**
```javascript
const superHero = "Batman";
console.log(superHero);
```

**superman.js**
```javascript
const superHero = "Superman";
console.log(superHero);
```

When you `require` both in `index.js`, they do not conflict because each is wrapped in its own function.

## Summary
- Every file in Node.js is a module.
- Every module is wrapped in a function before execution.
- This wrapper is responsible for **Encapsulation** and **Dependency Injection** (providing `require`, `module`, etc.).
