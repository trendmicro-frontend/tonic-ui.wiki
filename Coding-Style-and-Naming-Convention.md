### Basic component structure     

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

or

```jsx
import React, { forwardRef } from 'react';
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
      {typeof children === 'function' ? children() : children}
    </Box>
  );
});

Component.displayName = 'Component';

export default Component;
```

### The `variant` prop

* `solid` means both the border and the background are filled.
* `filled` means only the background is filled, except for the border.
* `outline` means only the border is filled.
* `unstyled` means no style is applied.