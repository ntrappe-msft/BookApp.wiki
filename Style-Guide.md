# React Style Guide
This guide only containers instructions for React TypeScript as they're the most common things everyone will touch. CSS and HTML are handled by one person and won't be defined here.

## Naming 

We're using React typescript which means files, components, enumerations, and states should all use **PascalCase**. Variables, functions, properties, and custom hooks can all use **camelCase**. Global variables should be in all caps.

### PascalCase
```javascript
// React Components
export default function Book() {
    return (< />);
}

const Todo = () => {
   //...
}
```

```javascript
// File Names
Book.css
Book.tsx
BookHelpers.tsx
```

```javascript
// React States
const [Title, SetTitle] = useState<string>('Untitled');
```

```javascript
// Enums
const RequestType = {
   //...
}
```

### camelCase
```javascript
// Variable Name
const userName = "name";
```

```javascript
// Function Name
const getFullName = (firstName, lastName) => {
    return `${firstName} ${lastName}`;
}
```

```javascript
// Object Properties
const user = {
  userName: "jdoe",
  firstName: "Jan",
  lastName: "Doe"
}
```

```javascript
// CSS Module Class Names
.headerContainer {
    display: "flex";
}
```

```javascript
// Custom Hooks
const withTimer = () => {
  //...
```

### ALL CAPS
```javascript
// Globals
const PI = 3.14159;
```

## Commenting

### File Header
```js
/**
 * This is a file-level comment.
 * It provides an overview of the contents of this file.
 * Author: Shiba Inu
 * Date: September 04, 2023
 */

import React from 'react';

// Rest of your code
```

### Function Descriptions
```js
import React from 'react';

/**
 * This is a function-level comment.
 * It describes the purpose and behavior of the function.
 * @param {string} name - The name to be displayed.
 * @returns {JSX.Element} - A React element representing a greeting.
 */
function HelloWorld({ name }) {
  // This is a single-line comment within the function.
  return <div>Hello, {name}!</div>;
}
```