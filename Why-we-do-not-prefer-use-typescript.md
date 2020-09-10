### Completeness and Soundness

1. ```completeness``` is the ability for a type checker to only ever catch errors that would happen at runtime. This comes at the cost of sometimes missing errors that will happen at runtime.

2. ```Soundness``` is the ability for a type checker to catch every single error that might happen at runtime. This comes at the cost of sometimes catching errors that will not actually happen at runtime.

https://flow.org/en/docs/lang/types-and-expressions/#toc-soundness-and-completeness


### Summary the disadvantages of typescript (half completeness)

1. unsound make the runtime not secure for type

2. not support runtime type checking

3. ```any``` exists somewhere

![tsgg](https://user-images.githubusercontent.com/8485590/92677921-793d8280-f357-11ea-853a-a77d454b27e4.jpeg)


refference

https://twitter.com/thecat/status/1297815067337961478?s=21
