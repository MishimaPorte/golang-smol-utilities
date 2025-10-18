# astgen

A handful of utilities to make working with go's "go/ast" module more pleasant.
The usage requires some basic source code general processing skills.

The entrypoint is `AstAcc` (stands for Ast Accumulator (a bad name, i am sorry)) class that has a handful of methods on it to generate a particular ast node.
Each `AstAcc` corresponds to a single file (the `.AsFile()` method converts the accumulated nodes into an `*ast.File` instance to use in conjuntion with, e.g., `go/format.Node` function).

## Important source code management notice
As dependency trees tend to grow big in languages such as golang the library is dependency-free and fully self-contained in a single source file. Users are encouraged to copy it verbatim into their projects instead of using the module system of the language.

## Important memory management usage
As syntax trees tend to grow big, an arena was intoduced to mitigate the issue of memory consumption and GC pressure. So only nodes allocated by the `AstAcc` can be used with it (though one `AstAcc` can use nodes of other `AstAcc` as long as they both live).
