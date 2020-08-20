The target of Sauron is improving the developing experience of Racket. Sauron should be able to:

1. operate Git(TODO)
2. fast
3. convenience for any language variants to have(currently, only supports `#lang racket`)
    1. auto-complete
    2. jump to definition
    3. jump to usage(selectable when many)
    4. open document
    5. refactoring utils
    6. error analyzing
4. math & logic symbol(keep improving)

About extendability, I want to use a logic programming language, for example, [racklog](https://docs.racket-lang.org/racklog/) to be the script language(maybe have to make one). The benefit is the two-way binding, the basic idea is from https://petevilter.me/post/datalog-typechecking/.