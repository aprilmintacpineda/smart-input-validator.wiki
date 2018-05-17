## General Format

```js
let errors = validator(
  // parameter 1 is user inputs
  {
    input1: 'value1',
    input2: 'value2'
  },
  // parameter 2 is the rules for the inputs
  {
    input1: 'rule1|rule2|rule3|rule4:value1,value2,value3|rule5:value1'
  },
  // parameter 3 is the optional custom error messages for the validations
  {
    input1: {
      rule1: 'error!',
      rule2: 'error!',
      rule3: 'error!',
      rule4: 'error!'
    }
  }
);
```

#### Length related validations

- `input1: 'exactLen:255'` -- a field whose exact string length is 255.
- `input1: 'minLen:8'` -- a field whose minimum string length is 8.
- `input1: 'maxLen:255'` -- a field whose maximum string length is 255.
- `input1: 'betweenLen:8,18'` -- a field whose maximum string length is 18 and minimum string length is 8.

#### Value related validations

- `input1: 'min:8'` -- a numeric field whose minimum value is 8.
- `input1: 'max:255'` -- a numeric field whose maximum value is 255.
- `input1: 'between:8,18'` -- a numeric field whose value should be 8 to 18.
- `input1: 'exactly:255'` -- a numeric field whose value should be exactly 255.
- `input1: 'required'` -- a field that should not be an empty __string__.
- `input1: 'email'` -- a field that should be a valid email.
- `input1: 'allowedChars:alphabets,spaces,numbers,decimals'` -- a field that is restricted only to a particular set of characters. Accepted values are **alphabets,spaces,numbers,decimals**. Note that if you specify **decimals** you don't need to specify **numbers**.
- `input1: 'in:choice 1,choice 2,choice 3,...n'` -- a field that is restricted only to the available choices.

#### Equality related validations

- `input1: 'equals:another_field'` -- a field that is equal to another field. `another_field` could be a field in the `fields` parameter or an actual value.
- `input1: 'regex:/([a-zA-Z])/'` -- a field that has specific characters allowed. Note that **regex** is affirmative. That means error occurs if `value.test(regex) == true`.
- `input1: 'notRegex:/([a-zA-Z])/'` -- a field that has specific characters allowed. Note that **notRegex** is negative. That means error occurs if `value.test(regex) == false`.
- `input1: 'bool'` -- a field that should be a boolean.