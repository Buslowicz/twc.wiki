TWC was created to help developing Polymer components, using TypeScript and all its benefits. This means less boilerplate and faster development thanks to static typing. Thanks to Ahead-of-Time compilation it can analyze the code and warn about any error. Furthermore, the same code can be compiled to either Polymer V1 or Polymer V2, according to the configuration.

## How it works
On the compilation, the TypeScript source is analyzed, imports and classes decorated with `@CustomElement()` are stored and transformed into final code. Thanks to separation of analysis and building layer, once analyzed file can be built as any target available (currently Polymer V1 and V2).

![TWC transformation](http://dbsoft.com.pl/hosting/twc.svg)

## Future direction
In the final shape, TWC will support building to other libraries (user will be able to define custom build targets, like Vue, Skate etc) and using own decorators (which will execute AOT).