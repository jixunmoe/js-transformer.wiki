Mixins
======

Mixins are used to extend the transformer method, handle different cases as the transformer walks through blocks.

See: [mixinSimple.js#L28-L62](https://github.com/JixunMoe/js-transformer/blob/1ba98af163ad094229a225d1e615193c28c4cf2d/src/mixin/mixinSimple.js#L28-L62) for more examples.

Available mixin:

* `simple`: Some simple constant folding and re-structuring.
* `scope`: experimental & simple case only; constant variable value annotator & replace mixin.
* [`jsfuck`](http://www.jsfuck.com/): unsafe
* [`aaencode`](http://utf-8.jp/public/aaencode.html): unmodified version only.

## Usage

```js
const AstTransformer = require('@jixun/js-transformer');

function mixinSample(transformer) {
  transformer.mixin(mixinSample);
}

mixinSample.setup = function (transformer) {
  transformer.hook("CallExpression", transformCallByPrefixHello);
};

function transformCallByPrefixHello(ctx, block) {
  if (block.callee.type === 'Identifier') {
    block.callee.name = 'Hello_' + block.callee.name;
  }

  return block;
}

// mixin to our Transformer
const t = new AstTransformer('c(d(1))');
t.mixin(mixinSample);
t.transform();
console.info(t.getCode());
```

Output:

    $ node sample.js
    Hello_c(Hello_d(1));
