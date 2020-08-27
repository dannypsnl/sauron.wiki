The target of Sauron is improving the developing experience of Racket. Sauron should be able to:

1. operate Git(TODO)
2. fast
3. convenience for any language variants to have(currently, only supports `#lang racket`)
    1. auto-complete
    2. jump to definition
    3. jump to usage and must selectable, let it feels like what vscode/IntelliJ did
    4. open document
    5. refactoring utils
        - rename
        - ? extract function
        - ? create structure from pair/list
    6. error analyzing
4. Helper window
    - REPL
    - terminal
    - Debugger
5. math & logic symbol(keep improving)

About extendability, I want to use a logic programming language, for example, [racklog](https://docs.racket-lang.org/racklog/) to be the script language(maybe have to make one). The benefit is the two-way binding, the basic idea is from https://petevilter.me/post/datalog-typechecking/.

### current status

- [x] auto-complete
- [x] jump to definition(based on DrRacket API, should be able to support all languages implements these API)
- [ ] jump to usage
- [ ] open document
- [x] refactoring
    - [x] renaming
- [ ] naive REPL
- [ ] naive terminal
- [ ] naive debugger
- [ ] naive Git