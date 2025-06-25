## AI prompt

Write your prompts in a clear and sequential order.

**Good ✅:**

```js
cy.ai('find input "Email" and type "john@example.com"')
```

**Bad ❌:**

```js
cy.ai('type "john@example.com" in input "Email"')
```

## Atomic prompts

Break long prompts into small parts. Why? Because longer prompts generate more code, which increases the chance of failure.

**Good ✅:**

```js
cy.ai('click label "Email" and type "john@example.com"')
cy.ai('click label "Password" and type "password123"')
cy.ai('click button "Submit"')
```

**Bad ❌:**

```js
cy.ai('click label "Email" and type "john@example.com", click label "Password" and type "password123", click button "Submit"')
```

## Cypress commands

If you know what Cypress command to use, then don't use `cy.ai`. For example, use [`cy.visit`](https://docs.cypress.io/api/commands/visit) when visiting URLs.

**Good ✅:**

```js
cy.visit('/')
```

**Bad ❌:**

```js
cy.ai('visit "/"')
```

## Wait for DOM

Since `cy.ai` sends the current HTML snapshot to the LLM, make sure the elements are present and visible.

**Good ✅:**

```js
cy.ai('click "Submit"')
cy.ai('wait for loading spinner to disappear')
cy.ai('click "Next"')
```

**Bad ❌:**

```js
cy.ai('click "Submit"')
cy.ai('click "Next"')
```
