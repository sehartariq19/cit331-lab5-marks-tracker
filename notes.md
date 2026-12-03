## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | ... | ... |

Each call of makeCounter creates its own private count.
That is why other() starts at 1 while nextId() continues counting.
## Hoisting

Output: 50

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

Function declarations can be called before they are
defined, but arrow functions stored in const cannot
be accessed before initialization.
## this

F2 returns undefined because an arrow function does
not have its own this. Using a regular method instead
allows this to refer to the object itself.