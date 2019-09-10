Welcome to the Rebellion wiki! There's not much here at the moment.

## List of Potential Use Cases for Rebellion Data Types

The [`rebellion/type`][rebellion-type] module is useful when clients need to define lots of plain data structs. Possible use cases:

- Metapict [`structs.rkt`][metapict-types] file, which defines tons of geometry-related structs. Also see the [`system.rkt`][metapict-coordinate-system] file, which proposes a sort of coordinate-system-agnostic geometry API.
- Remacs, an emacs clone built with Racket, has a [`representation.rkt`][remacs-types] file that defines its core data model for editor buffers and file positions in terms of a bunch of structs.
- Scribble's core data model for documents and their content is defined in [`scribble/struct.rkt`][scribble-types] and [`scribble/core.rkt`][scribble-types-core].

## Script to find Rebellion clients

[This script][rebellion-clients-script] finds all of the packages that directly depend on Rebellion. As of September 2019, the only two client packages are [`chess`][chess-package] and [`rpn`][rpn-package].

[chess-package]: https://pkgs.racket-lang.org/package/chess
[metapict-coordinate-system]: https://github.com/soegaard/metapict/blob/master/metapict/system.rkt
[metapict-types]: https://github.com/soegaard/metapict/blob/master/metapict/structs.rkt
[rebellion-clients-script]: https://gist.github.com/jackfirth/a6f4cc0631d08206aa772770c080bb02
[rebellion-type]: https://docs.racket-lang.org/rebellion/Data_Types.html
[remacs-types]: https://github.com/soegaard/remacs/blob/master/representation.rkt
[rpn-package]: https://pkgs.racket-lang.org/package/rpn
[scribble-types]: https://github.com/racket/scribble/blob/master/scribble-lib/scribble/struct.rkt
[scribble-types-core]: https://github.com/racket/scribble/blob/master/scribble-lib/scribble/core.rkt
