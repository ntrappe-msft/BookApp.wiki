# Style Guide

## Naming 

We're using React typescript which means files, components, variables, and functions should all use **PascalCase**.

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