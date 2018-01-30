# List of Validation Rules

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

- `input1: 'len:255'` -- a field with an exact length.
- `input1: 'min:8'` -- a field with minimum string length.
- `input1: 'max:255'` -- a field with maximum string length.
- `input1: 'between:8,18'` -- a field with a minimum and maximum length.

#### Value related validations

- `input1: 'required'` -- a non empty value field.
- `input1: 'email'` -- a field that should be a valid email.
- `input1: 'allowedChars:alphabets,spaces,numbers,decimals'` -- a field that is restricted only to a particular set of characters. Accepted values are **alphabets,spaces,numbers,decimals**. Note that if you specify **decimals** you don't need to specify **numbers**.
- `input1: 'in:choice 1,choice 2,choice 3,...n'` -- a field that is restricted only to the available choices.

#### Equality related validations

- `input1: 'equals:input_2'` -- a field that is equal to another field.
- `input1: 'regex:/([a-zA-Z])/'` -- a field that has specific characters allowed. Note that **regex** is affirmative. That means if that error occurs if `value.test(regex) == true`.
- `input1: 'notRegex:/([a-zA-Z])/'` -- a field that has specific characters allowed. Note that **notRegex** is negative. That means if that error occurs if `value.test(regex) == false`.