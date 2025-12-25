# Node.js Path Module Cheatsheet

Based on [Node.js Tutorial - 19 - Path Module](https://www.youtube.com/watch?v=ghUIlSNRru0&list=PLC3y8-rFHvwh8shCMHFA5kWxD9PaPwxaY&index=19).

## 1. Introduction
The `path` module provides utilities for working with file and directory paths. It is cross-platform, meaning it handles the differences between Windows (`\`) and POSIX (`/`) separators automatically.

```javascript
const path = require('node:path');
```

## 2. Key Methods

### `path.basename(path)`
Returns the last portion of a path (the filename).
```javascript
path.basename('/users/test/index.html'); // 'index.html'
```

### `path.extname(path)`
Returns the extension of the file.
```javascript
path.extname('index.html'); // '.html'
```

### `path.parse(path)`
Returns an object whose properties represent significant elements of the path.
```javascript
path.parse('/users/test/index.html');
/*
{
  root: '/',
  dir: '/users/test',
  base: 'index.html',
  ext: '.html',
  name: 'index'
}
*/
```

### `path.format(pathObject)`
The opposite of `path.parse()`. It returns a path string from an object.

### `path.isAbsolute(path)`
Returns `true` if the path is an absolute path.

### `path.join(...paths)`
Joins all given path segments together using the platform-specific separator.
```javascript
path.join('/users', 'test', 'index.html'); 
// Windows: '\users\test\index.html'
// POSIX: '/users/test/index.html'
```

### `path.resolve(...paths)`
Resolves a sequence of paths into an **absolute path**. It works from right to left, prepending each path until an absolute path is formed.
```javascript
path.resolve('folder', 'subfolder', 'file.txt');
// Returns: 'C:\Current\Working\Dir\folder\subfolder\file.txt'
```

## 3. `join` vs `resolve`

| Method |
| :--- | Description | :--- |
| **`path.join`** | Simply concatenates segments. Doesn\'t care if the result is absolute. |
| **`path.resolve`** | Always returns an **absolute path**. If you don\'t provide a root, it uses the current working directory. |

## Summary
- Use `path` for all path manipulations to ensure your code works on Windows and Linux/Mac.
- `path.join` is for relative/concatenation.
- `path.resolve` is for absolute paths.
