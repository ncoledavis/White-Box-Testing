# White Box Testing Practice

This is my practice assignment for white box testing. The app is a small Todo List made with React. I wrote tests for the three functions in `src/todoUtils.ts` using Jest.

## What I learned

White box testing means you read the code first and then write tests based on how it actually works. Before this I would've just clicked around the app and hoped it worked. These are the three kinds of coverage I practiced:

- **Statement coverage:** Every line of code runs at least once.
- **Branch coverage:** Both the true and false sides of an `if` get tested.
- **Loop coverage:** A loop gets tested with zero items, one item, and a bunch of items.

## What I tested

All my tests are in one file, `src/todoUtils.test.ts`. It has three suites (a `describe` block for each function).

1. **`createTodo`** has one test. The function has no `if` statements, so one call runs every line. I checked that the text is right, `done` starts as `false`, and the `id` is a number.
2. **`addTodo`** has two tests, because there is one `if` that checks for blank text.
   - Blank text (just spaces) gives back the same list.
   - Real text adds a new todo to the list.
3. **`countDone`** has three tests for the `for` loop.
   - Empty list gives 0, so the loop runs zero times.
   - One finished todo gives 1, so the loop runs once.
   - Three todos where two are done gives 2. The loop runs several times, and the `if` inside it is both true and false.

## How to run it

```bash
cd todo-app
npm install
npm run dev        # runs the app in the browser
npm test           # runs the tests
npm run coverage   # runs the tests with a coverage report
```

## Results

All 6 tests pass, and the coverage report shows 100% for everything:

| File         | % Stmts | % Branch | % Funcs | % Lines |
| ------------ | ------- | -------- | ------- | ------- |
| todoUtils.ts | 100     | 100      | 100     | 100     |

## Notes

- I added a `coverage` script to `package.json` because the instructions said to run `npm run coverage` but it wasn't there yet.
- AI helped me understand some parts of the assignment and helped me write this file.
