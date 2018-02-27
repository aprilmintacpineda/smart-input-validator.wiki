smart-input-validator@1.1.3

## What it does

`_$options` is an object that can be added to the second parameter, which is the validation rules. It basically tells the validator how to behave.

## Usage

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

The codes above will output:

```js

[ 'allowedChars error message for value1.',
  'value1 must be 8 to 18 characters long.',
  'value1 must be at least 8 characters long.',
  'value2 has invalid characters.',
  'betweenLen error message for value2.',
  'value2 must be at least 8 characters long.' ]
```

This is the default behavior. If you provide `_$options` you can change the way it behaves. `_$options` can be provided like so:

```
import validator from 'smart-input-validator';

const errors = validator({
  value1: 'val',
  value2: 'val',
}, {
  value1: 'allowedChars:numbers|betweenLen:8,18|minLen:8',
  value2: 'allowedChars:numbers|betweenLen:8,18|minLen:8',
  _$options: {
    stopAtFirstError: true
  }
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

The codes above will ouput:

```
[ 'allowedChars error message for value1.',
  'value2 has invalid characters.' ]
```

## Options

- `_$options.stopAtFirstError` -- __not required__ -- tells the validator to stop at the very first error occurrence, so if an error was encountered on the very first occurrence, the validation will stop there and move to validated the next field.