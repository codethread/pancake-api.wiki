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

```bash
/home/adam/dev/js/node/pancake/dist/main.7c5c46920eeb4183b0c6.hot-update.js:25
                if (error) {
                ^

ReferenceError: error is not defined
    at Request.request__WEBPACK_IMPORTED_MODULE_0___default [as _callback] (/home/adam/dev/js/node/pancake/dist/main.7c5c46920eeb4183b0c6.hot-update.js:25:17)
    at Request.self.callback (/home/adam/dev/js/node/pancake/node_modules/request/request.js:186:22)
    at Request.emit (events.js:127:13)
    at Request.<anonymous> (/home/adam/dev/js/node/pancake/node_modules/request/request.js:1163:10)
    at Request.emit (events.js:127:13)
    at IncomingMessage.<anonymous> (/home/adam/dev/js/node/pancake/node_modules/request/request.js:1085:12)
    at Object.onceWrapper (events.js:219:13)
    at IncomingMessage.emit (events.js:132:15)
    at endReadableNT (_stream_readable.js:1101:12)
    at process._tickCallback (internal/process/next_tick.js:152:19)


/home/adam/dev/js/node/pancake/dist/server.js:941
                if (error) {
                ^

ReferenceError: error is not defined
    at Request.reqCallback [as _callback] (/home/adam/dev/js/node/pancake/dist/server.js:941:17)
    at Request.self.callback (/home/adam/dev/js/node/pancake/node_modules/request/request.js:186:22)
    at Request.emit (events.js:127:13)
    at Request.<anonymous> (/home/adam/dev/js/node/pancake/node_modules/request/request.js:1163:10)
    at Request.emit (events.js:127:13)
    at IncomingMessage.<anonymous> (/home/adam/dev/js/node/pancake/node_modules/request/request.js:1085:12)
    at Object.onceWrapper (events.js:219:13)
    at IncomingMessage.emit (events.js:132:15)
    at endReadableNT (_stream_readable.js:1101:12)
    at process._tickCallback (internal/process/next_tick.js:152:19)
```