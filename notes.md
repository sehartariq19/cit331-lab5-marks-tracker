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
## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?

Answer: G2 created a new object using the spread operator.
G3 referred to the same object, so changing it also changed
the original object.

2. Why is F2 undefined, and how would you fix it?

Answer: An arrow function does not have its own this.
Using read() { return this.label; } fixes the problem.

3. When is ?? better than || ?

Answer: The ?? operator is better when 0, false or an
empty string is a valid value. It only replaces null
or undefined.

4. Which error name did JSON.parse produce for single-quoted text?

Answer: SyntaxError, because JSON requires double quotes
around property names.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

Answer: JSON.stringify converts objects into text for
storage. JSON.parse converts the stored text back into
JavaScript objects.
## Sorting

Sorting the original array changes the order of the
actual records. Using [...records] creates a copy,
so sorting changes only the displayed order and
keeps the original data unchanged.
## Backup tools tests

- Removed records remain deleted after reload.
- Export JSON displays the current records.
- Invalid JSON is rejected.
- Non-array JSON is rejected.
- Invalid records are rejected.
- Exported records can be restored.
- Clear all removes every record.
- Load sample data restores 12 records.
## Storage and security

1. Why did the hostile record not appear?

Answer: The record failed validation because its
course code did not match the required pattern.
Therefore, it was filtered out when loading data.

2. Which two defences protected the website?

Answer: Validating records on load rejects invalid
data. Using textContent prevents user input from
being interpreted as HTML.

3. Why is client-side validation alone not enough?

Answer: Users can modify browser data and bypass
JavaScript validation. A real application must also
validate data on the server.
## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |
## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|---|---|---|
| 1 | Returned undefined | Missing return in arrow function | Used implicit return |
| 2 | Incorrect number order | Default sort compares text | Added numeric comparator |
| 3 | 50 marks returned false | Used greater than instead of greater than or equal | Changed to >= |
| 4 | Returned NaN | Loop accessed an invalid index | Changed <= to < |
| 5 | Empty array caused an error | Missing initial value in reduce | Returned 0 for empty array and added initial value |
| 6 | Wrong records were retained | Assignment used instead of comparison | Used !== |
| 7 | Returned undefined | forEach does not return an array | Replaced forEach with map |
| 8 | Original object changed | Both variables referenced the same object | Used spread operator |
| 9 | Invalid JSON caused an error | No error handling | Added try/catch |
| 10 | CIT3315 was accepted | Missing regex anchors | Added ^ and $ |