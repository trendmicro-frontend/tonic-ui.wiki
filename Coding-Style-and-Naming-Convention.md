### Basic component structure     

```jsx
import React, { forwardRef } from 'react';

const Component = forwardRef((props, ref) => {
  return (
    <Box ref={ref} />
  );
});

Component.displayName = 'Component';

export default Component;
```

or

```jsx
import React, { forwardRef } from 'react';

const Component = forwardRef((
  {
    children,
    onClick,
    ...rest
  },
  ref,
) => {
  return (
    <Box
      ref={ref}
      onClick={onClick}
      {...rest}
    >
      {typeof children === 'function' ? children() : children}
    </Box>
  );
});

Component.displayName = 'Component';

export default Component;
```