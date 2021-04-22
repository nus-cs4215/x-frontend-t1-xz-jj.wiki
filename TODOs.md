This document describes the list of future extensions that can be done for SICPy Academy's `x-frontend`.

### Table of Contents

[Linting](##linting)

## Linting
The current linting functionalities are relatively basic as we rely on the available implementation that came with React-Ace. 

To make SICPy Academy a more immersive environment, sublanguage/ chapter level linting functionalities are necessary. 

To realize this, one will need to make use of the `getModeString` from `utils/AceHelper` and supply the corresponding mode to `aceEditorProps`.

Further implementation in `utils/AceHelper` is necessary in order to map the corresponding variant/ sublanguage to their supported syntaxes. Similarly, the modes have to be defined in `x-slang` (see [here]()).

<!-- - [ ] Source chapter level auto-completion: having colour-coded syntaxes on allowed keywords and helper functions, depending on which source x the user had selected.

- [ ] Replace python AST generation by other parser (such as ANTLR). This enables more fine-grained control over error messages. 

- [ ] Inclusion of source chapter X helper functions.  -->

