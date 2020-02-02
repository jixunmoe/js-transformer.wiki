* Use [`mixin`](mixins) to support different obfuscator.

## Basic API

```js
const AstTransformer = require('js-transformer');
const mixinSimple = require('js-transformer/mixin/mixinSimple');

const transformer = new AstTransformer(input);
transformer.mixin(mixinSimple, mixin2, ...); // other mixins...
transformer.transform(); // do the magic
// other magic here
transformer.getCode(); // Convert the code to string.
```

### `transformer.walk(block, callback)`

For each block has been visited, `callback(transformer, block)` will be called, and its return value will be used to replace it in place.

### `transformer.castToLiteral(block)`

Try to detect its static value from a given block, e.g.

```js
const v = transformer.castToLiteral({
  type: 'Literal',
  value: 'hello!'
});
```

Variable `v` will be `[true, "hello!"]`.

If failed, `!v[0]` will evaluate to `true` (i.e. it will be guaranteed to be a falsy value but not `false`).

Alternative way:

```js
const [ok, value] = transformer.castToLiteral(...);
if (ok) {
  ...
}
```

### `transformer.castAllToLiteral(blocks)`

Similar to `transformer.castToLiteral` but error checks are done for each item before returning.

```js
const v = transformer.castToLiteral([{
  type: 'Literal',
  value: 'hello!'
}, {
  type: 'Literal',
  value: 2
}]);
```

The variable `v` will be `["hello!", 2]`.

If failed, a falsy will be returned (i.e. no array).

```js
const v = transformer.castAllToLiteral(null);

// v === null
```


