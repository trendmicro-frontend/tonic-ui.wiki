### Basic Component

```jsx
import React, { forwardRef } from 'react';
import { useComponentStyle } from './styles';

const Component = forwardRef((props, ref) => {
  const styleProps = useComponentStyle();

  return (
    <Box
      ref={ref}
      {...styleProps}
      {...props}
    />
  );
});

Component.displayName = 'Component';

export default Component;
```

### Function as Child Component (FaCC)

```jsx
import React, { forwardRef } from 'react';
import runIfFn from '../utils/runIfFn';
import { useComponentStyle } from './styles';

const Component = forwardRef((
  {
    children,
    variant,
    ...rest
  },
  ref,
) => {
  const styleProps = useComponentStyle({ variant });

  return (
    <Box
      ref={ref}
      {...styleProps}
      {...rest}
    >
      {runIfFn(children)}
    </Box>
  );
});

Component.displayName = 'Component';

export default Component;
```

### Context Provider

```jsx
import memoize from 'micro-memoize';
import React, { forwardRef } from 'react';
import runIfFn from '../utils/runIfFn';
import { ComponentContext } from './context';
import { useComponentStyle } from './styles';

const getMemoizedState = memoize(state => ({ ...state }));

const Component = forwardRef((
  {
    children,
    variant,
    ...rest
  },
  ref,
) => {
  const context = getMemoizedState({ variant });
  const styleProps = useComponentStyle({ variant });

  return (
    <ComponentContext.Provider value={context}>
      <Box
        ref={ref}
        {...styleProps}
        {...rest}
      >
        {runIfFn(children, context)}
      </Box>
    </ComponentContext.Provider>
  );
});

Component.displayName = 'Component';

export default Component;
```

### The `variant` prop

* `solid` means the background and the border are filled with the same color.
   - `Alert`, `Badge`, `Divider`, `FlatButton`, `Tag`
* `filled` means the background and the border are filled with different colors.
   - `Input`, `Select`, `Textarea`
* `outline` means only the border is filled.
   - `Alert`, `FlatButton`, `Input`, `Select`, `Table`, `Textarea`
* `unstyled` means no style is applied.
   - `Input`, `Select`, `Textarea`
* `default` means the component's default style.
   - `Button`, `Table`