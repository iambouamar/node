# Node.js Built-in Modules Cheatsheet

Based on [Node.js Tutorial - 18 - Built-in Modules](https://www.youtube.com/watch?v=ghUIlSNRru0&list=PLC3y8-rFHvwh8shCMHFA5kWxD9PaPwxaY&index=18).

## 1. What are Built-in Modules?
Built-in modules are modules that come bundled with the Node.js runtime. You don't need to install them via npm; they are ready to use immediately.

## 2. Common Built-in Modules Categories

### 1. Path
Utilities for working with file and directory paths.
```javascript
const path = require('node:path');
```

### 2. Events
A module to work with the Event Emitter pattern (the core of Node.js's asynchronous architecture).
```javascript
const EventEmitter = require('node:events');
```

### 3. File System (fs)
Allows you to interact with the file system (read, write, delete files/folders).
```javascript
const fs = require('node:fs');
```

### 4. Stream
Used for handling streaming data.
```javascript
const stream = require('node:stream');
```

### 5. HTTP
Enables Node.js to transfer data over the Hyper Text Transfer Protocol (HTTP). Used to create servers.
```javascript
const http = require('node:http');
```

## 3. The `node:` Protocol
In recent versions of Node.js, it is a best practice to prefix built-in modules with `node:`. This makes it clear that the module is a built-in one and avoids conflicts with npm packages of the same name.

```javascript
// Recommended
const fs = require('node:fs');

// Still works (Legacy)
const fs = require('fs');
```

## 4. How to Use
Since they are built-in, you simply `require` them (CommonJS) or `import` them (ESM) without a relative path.

```javascript
// CommonJS
const path = require('node:path');

// ES Modules
import path from 'node:path';
```

## Summary
- Built-in modules provide core functionality (I/O, Networking, Paths).
- No installation needed.
- Use the `node:` prefix for clarity and safety.
