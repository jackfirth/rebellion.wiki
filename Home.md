Welcome to the rebellion wiki!

There's not much here yet. All I'm using this for at the moment is to list possible use cases for things.

## Potential Use Cases for Rebellion Types

The [`rebellion/type`][rebellion-type] module is useful when clients need to define lots of plain data structs. Possible use cases:

- Metapict [`structs.rkt`][metapict-types] file, which defines tons of geometry-related structs.
- Remacs, an emacs clone built with Racket, has a [`representation.rkt`][remacs-types] file that defines its core data model for editor buffers and file positions in terms of a bunch of structs.
- Scribble's core data model for documents and their content is defined in [`scribble/struct.rkt`][scribble-types] and [`scribble/core.rkt`][scribble-types-core].

[metapict-types]: https://github.com/soegaard/metapict/blob/master/metapict/structs.rkt
[rebellion-type]: https://docs.racket-lang.org/rebellion/Data_Types.html
[remacs-types]: https://github.com/soegaard/remacs/blob/master/representation.rkt
[scribble-types]: https://github.com/racket/scribble/blob/master/scribble-lib/scribble/struct.rkt
[scribble-types-core]: https://github.com/racket/scribble/blob/master/scribble-lib/scribble/core.rkt
