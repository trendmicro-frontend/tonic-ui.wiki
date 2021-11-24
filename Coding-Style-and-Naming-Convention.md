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
    onClick,
    ...rest
  },
  ref,
) => {
  const styleProps = useComponentStyle();

  return (
    <Box
      ref={ref}
      onClick={onClick}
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