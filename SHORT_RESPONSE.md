# Short Response Questions

Answer each question completely but concisely. Use proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or MDN, but do NOT copy and paste definitions verbatim — write answers in your own words.

You can earn up to **6 points per question** (3 points for technical content, 3 points for writing quality).

Before submitting, use a spell checker to ensure your responses are free of grammar and spelling errors.

---

### Question 1: Scope

The following code throws a `ReferenceError` at runtime. Explain **why** this error occurs. Your answer must use the word **scope**.

```js
const calculateFinalPrice = (price, hasCoupon) => {
  const taxMultiplier = 1.1;
  if (hasCoupon) {
    let finalPrice = (price - 5) * taxMultiplier;  
  } else {
    let finalPrice = price * taxMultiplier;
  }
  return finalPrice;
}

calculateFinalPrice(50, true);
```

**Your Answer:**
This error occurs because `if-else` blocks have their own scope. The variable `finalPrice` is declared with `let` inside both the `if` and `else` blocks. When the code tries to return `finalPrice` outside of the `if-else` scope, the variable does not exist there because it is out of scope and return `ReferenceError`.

### Question 2: Encapsulation and Private Fields

Explain what **encapsulation** means in object-oriented programming. What does the `#` syntax do in a JavaScript class, and why is it useful?

**Your Answer:**
Encapsulation is hiding an object's variables and making sure they cannot be changed accidentally. It helps protect an object's data from unwanted changes. The `#` syntax do in a JavaScript class is to create a private field. It can only be accessed inside the class and cannot be accessed from outside the class.

### Question 3: Flexbox vs. CSS Grid

Explain the difference between **Flexbox** and **CSS Grid** and provide an example of a component of a website that would use each.

**Your Answer:**
**Flexbox** is a one-dimensional layout system that creates a flexible container around items. An example is a top navbar and you want all the items in a row.  **CSS Grid** is a two-dimensional layout system that organizes items using rows and columns. An example is needed to fit 1-3 cards in a row when you have 25 card components.

---

### Question 4: Async Execution Order

In what order will the numbers be logged when this code runs? List them and explain why they appear in that order.

```js
console.log('1');

const loadRecipe = async (id) => {
  console.log('2');
  const response = await fetch(`https://dummyjson.com/recipes/${id}`);
  const data = await response.json();
  console.log('3');
  return data;
};

loadRecipe(1);
console.log('4');
```

**Your Answer:**
The output will be logged in this order: `'1', '2', '4', '3'`.

The first `console.log('1')` prints because it is outside of the `loadRecipe` function, so it runs first when the code starts. When `loadRecipe(1)` is invoked, it goes inside the function and prints `console.log('2')`. Then it reaches the `await fetch()` which pauses the function while it waits for the response to finish. While it is waiting, the rest of the code continues running, so `console.log('4')` prints next. Once the fetch and JSON response are completed, the function continues and prints `console.log('3')`.

---
