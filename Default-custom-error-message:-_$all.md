smart-input-validator@^1.1.3

## What it does

`_$all` is a `string` that basically acts as the default error that you can provide. If a field has an error and you did not provide a custom error message for that field, __but__ the `_$all` was provided on that field, then it will use it.

## Use case

- If you want two or more validation rules to have the same error messages.

## Usage

You provide `_$all` in the `custom error messages` parameter.

```js
import validator from 'smart-input-validator';

const errors = validator({
  value1: 'val',
  value2: 'val',
}, {
  value1: 'allowedChars:numbers|betweenLen:8,18|minLen:8',
  value2: 'allowedChars:numbers|betweenLen:8,18|minLen:8'
}, {
  value1: {
    allowedChars: 'allowedChars error message for value1.'
  },
  value2: {
    betweenLen: 'betweenLen error message for value2.'
  }
});

console.log(errors);
```

The codes above will output.

```js
[ 'allowedChars error message for value1.',
  'value1 must be 8 to 18 characters long.',
  'value1 must be at least 8 characters long.',
  'value2 has invalid characters.',
  'betweenLen error message for value2.',
  'value2 must be at least 8 characters long.' ]
```

Built-in default error message was given as errors. But if you provide `_$all`:

```js
import validator from 'smart-input-validator';

const errors = validator({
  value1: 'val',
  value2: 'val',
}, {
  value1: 'allowedChars:numbers|betweenLen:8,18|minLen:8',
  value2: 'allowedChars:numbers|betweenLen:8,18|minLen:8'
}, {
  value1: {
    allowedChars: 'allowedChars error message for value1.',
    _$all: 'default custom error message for value1.'
  },
  value2: {
    betweenLen: 'betweenLen error message for value2.',
    _$all: 'default custom error message for value2.'
  }
});

console.log(errors);
```

The codes above will now output:

```js
[ 'allowedChars error message for value1.',
  'default custom error message for value1.',
  'default custom error message for value2.',
  'betweenLen error message for value2.' ]
```

Now the `_$all` was used as default error message.
