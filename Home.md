# Welcome to the pancake wiki!

## Code choices

### assignments

**var**: intending to used across lots of scopes

```js
let data;
try {
    data await data;
}
...
```

**let**: containing the scope to the current block

```js
for(var i = 0; ...)
```

**const**: when reassignment won't happen - use `Object.freeze` on arrays and objects

## Functions

**Lambda functions** (aka arrow functions): to a minimum, mostly inside higher order functions

**named functions**: preferred due to explicit names in stack traces