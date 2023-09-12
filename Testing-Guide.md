# Testing Guide

#### Table of Contents
1. [Getting Started](#getting-started)
1. [Component Testing: React Components](#react-component)
2. [Component Testing: Functions](#functions)
3. [E2E Testing](#end-to-end-e2e-testing)
4. [Performance Testing](#performance-testing)

## Getting Started
```javascript
// Install dependencies
npm i cypress --save-dev
npm i @types/jest --save-dev
```
```javascript
// Run Cypress with UI
npx cypress open
// Run only component tests
npx cypress run --component
// Run only end-to-end tests
npx cypress run --e2e
```

## Syntax
- [Cypress Component Test Examples](https://docs.cypress.io/guides/component-testing/react/examples)
- Cypress uses **Chai** commands to write test. [Find all the commands here.](https://www.chaijs.com/api/bdd/)

## Component Testing
### React Components
Let's say we've defined the following component in `Book.tsx`:
```javascript
// in Book.tsx
function Book() {
    return (
    <>
      <p id="book-text">Hello World</p>
      <p class="welcome">Hola Mundo</p>
    </>
  )
}
export default Book;
```

To test _just_ the component, we first need to 'mount' it so see what elements or values it has inside. Let's create a file, `Book.cy.tsx`. All component test files should follow the naming convention of `<component name>.cy.tsx`. Make sure to use `describe()` to hold a set of tests and `it()` for each individual test.

First, just mount the component so it's "attached" to a fake DOM.

```javascript
// in Book.cy.tsx
describe('Render Book Component', () => {
    it('Mount <Book />', () => {
        cy.mount(<Book />)
    })
})
```

If tests pass on this, good, the Book component is now exposed. Next, let's check if the paragraph element has the text we'd expect. We'll find the element via its ID.

```javascript
// in Book.cy.tsx
describe('Render Book Component', () => {
    it('Mount + Check Contents of <Book />', () => {
        cy.mount(<Book />)
        // Find element via ID
        cy.get('#book-text').should('have.text', 'Hello World')
        // Find element via class
        cy.get('.welcome').should('have.text', 'Hola Mundo')
    })
})
```

### Functions
`Book.tsx` is just the React component but it needs the help of a few functions. We define these helper functions in a file `BookHelpers.tsx`. Each of these functions is a **named function** rather than a **default function**.

```javascript
// in BookHelpers.tsx
export function GetWords() {
    return "there are many words";
}
```

We exported that function to expose it to other files to be used. We can then import it in a test file and check its return values. In `Book.cy.tsx` we'll add another set of tests:

```javascript
// in Book.cy.tsx
describe('Test GetWords()', () => {
    it('Default Function Call', () => {
        const result = GetWords()
        expect(result).contains('words')
    })
})
```

## End-to-End (E2E) Testing

## Backend Testing
TBD

## Performance Testing
TBD