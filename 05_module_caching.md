# Node.js Module Caching Cheatsheet

Based on [Node.js Tutorial - 13 - Module Caching](https://www.youtube.com/watch?v=JQfOtwfDohY).

## 1. What is Module Caching?
When you load a module using `require()` for the first time, it is executed and cached. Subsequent calls to `require()` return the **cached export object**, they do not re-execute the module code.

## 2. Example: Caching in Action
Let's see how object references persist.

**super-hero.js**
```javascript
class SuperHero {
    constructor(name) {
        this.name = name;
    }
    getName() {
        return this.name;
    }
    setName(name) {
        this.name = name;
    }
}
// We export an INSTANCE (an object)
module.exports = new SuperHero("Batman");
```

**index.js**
```javascript
const superHero = require('./super-hero');
console.log(superHero.getName()); // Batman

superHero.setName("Superman");
console.log(superHero.getName()); // Superman

// Require the module again
const newSuperHero = require('./super-hero');
// Expectation: "Batman" (new instance)
// Reality: "Superman" (cached instance)
console.log(newSuperHero.getName()); 
```
**Why?** Because `require` cached the object returned by `new SuperHero("Batman")`. Both variables point to the **same object** in memory.

## 3. How to Avoid Caching?
To get a fresh instance every time, you should export the **Class** (or a factory function) instead of an instance.

**super-hero.js**
```javascript
class SuperHero {
    constructor(name) {
        this.name = name;
    }
    getName() { return this.name; }
    setName(name) { this.name = name; }
}

// Export the CLASS itself
module.exports = SuperHero;
```

**index.js**
```javascript
const SuperHero = require('./super-hero');

const batman = new SuperHero("Batman");
console.log(batman.getName()); // Batman
batman.setName("Bruce Wayne");
console.log(batman.getName()); // Bruce Wayne

const superman = new SuperHero("Superman");
console.log(superman.getName()); // Superman
```

## Summary
- **Module Caching**: Helps performance by loading modules only once.
- **Shared State**: If you export an object, that state is shared across your entire application.
- **Unique Instances**: Export the Class or a Function if you need separate instances for different modules.
