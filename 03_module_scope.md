# Node.js Module Scope Cheatsheet

Based on [Node.js Tutorial - 11 - Module Scope](https://www.youtube.com/watch?v=RR5zEGU7TqY).

## 1. The Module Wrapper
In Node.js, every module is wrapped in an **IIFE** (Immediately Invoked Function Expression) before execution. This means your code isn't running in the global scope, but inside a function body.

```javascript
(function(exports, require, module, __filename, __dirname) {
  // Your module code actually lives here
});
```

This wrapper provides **5 important arguments** to every module:

## 2. The 5 Arguments

### 1. `__filename`
- **Description**: The absolute path of the current file.
- **Example**: `C:\Users\belouahhabi\Documents\learn\node\index.js`

### 2. `__dirname`
- **Description**: The absolute path of the directory containing the current file.
- **Example**: `C:\Users\belouahhabi\Documents\learn\node`

```javascript
console.log(__filename);
console.log(__dirname);
```

### 3. `exports`
- **Description**: A reference to `module.exports`. Used to export properties.
- **Note**: Covered in detail in Tutorial 10.

### 4. `module`
- **Description**: An object representing the current module. It contains `exports`, `id`, `filename`, `loaded`, `children`, and `paths`.

### 5. `require`
- **Description**: A function to import other modules.

## 3. Verify the Wrapper
You can see the wrapper arguments by intentionally throwing an error or logging the `arguments` object (though `arguments` is deprecated in strict mode/ESM, it works in standard CommonJS).

```javascript
// verification.js
console.log(arguments); // prints the 5 arguments
```

## Summary
- Your code is **private** because it's inside a function.
- You have access to global-looking variables (`__dirname`, `module`, etc.) because they are **parameters** of that wrapper function.

