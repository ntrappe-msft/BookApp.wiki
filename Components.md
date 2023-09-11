# Components
## Example
### Requirements
To create a component in React, there are a few key things it must have:
- the file name should match the component name
- we must use `export default` on the component to expose it
- it must import React
- its elements must be encapsulated in `return (<> </>)`

### Basic Structure
Let's create a basic component called **Placeholder**. All components in React should follow PascalCase (aka capitalize the first letter of each word).

We'll create a file `Placeholder.tsx` in `src/components`.

```javascript
import React from 'react';

function Placeholder() {
    return (
    <></>
    )
}

export default Placeholder;
```

### Importing Functions
If you want it to use functions from another file, you can import them at the top like so:
```javascript
// HelperFunctions.tsx
export function HelperFunction1() { return "sup"; }
export function HelperFunction2() { return 3; }
```
```javascript
// Placeholder.tsx
import React from 'react'
import { HelperFunction1, HelperFunction2 } from 'HelperFunctions.tsx';
```

### Adding Elements
In React, when we create a component, we're basically running HTML. Think of your component as layers of HTML elements that are encapsulated in the wrapper `< />` and exposed to the DOM.

```javascript
import React from 'react';
import { HelperFunction1, HelperFunction2 } from 'HelperFunctions.tsx';

function Placeholder() {
    return (
    <>
        <h1 id="placeholder-title">PLACEHOLDER</h1>
        <p id="placeholder-text">This component uses <HelperFunction2 />elements.</p>
        <div id="placeholder-section">
            <p>Wow another line of text</p>
        </div>
    </>
  )
}

export default Placeholder;
```