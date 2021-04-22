This is intended as a quick development reference on how to extend x-frontend with other variants.

In this project, we extend x-frontend to support our series of sublanguages of **SICPy**.

### Table of Contents
[Set Up](#set-up) 

[Program Entry Point](#program-entry-point)

[Adding New Variants/ Sublanguages](#adding-new-variants)

[Linting](#linting)

[Good to Know](#good-to-know)

## Set Up
Refer to [README.md](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/blob/master/README.md) to get things up and ready.

## Program Entry Point
User input from the playground is received by the method `call_variant`, under `src/commons/sagas/WorkspaceSaga.ts:`.

This is where `x-frontend` hands over the program over to `x-slang` via the method `runInContext`, more details on that will be discussed in `x-slang`'s documentation. 

## Adding New Variants
Here, we treat the sublanguages as different variants instead of chapters as what is implemented in the `cadet-frontend` for Source Academy.

To introduce new variants/ sublanguages to this project, please see `src/commons/application/ApplicationTypes.ts`. 
It should only involve two lines of code, per sublanguage.

Aside from `x-frontend`, you would need to declare the corresponding variant over at `x-slang`'s `src/types.ts` as well.
More on that will be discussed [here]().

## Linting
The development/ editor environment on `x-frontend`/ `cadet-frontend` is powered by the React-Ace project. 

Most of the related implementations for `x-frontend` can be found under `src/editor`.

In this project, we rely on the built in linting functionalities provided for Python.
Details on how that was realized can be found under `src/editor/Editor.tsx`.
In short, it involves configuration tweaks on the `aceEditorProps` variable.

To make the SICPy Academy experience more immersive, fine-grained linting is necessary.
However, due to time constraints, we omit that for the time being. More details on that can be found [here](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki/TODOs). 

## Good to Know
The initial `x-frontend` repository provided is a deeply watered down version of the `cadet-frontend` where variant/ sublanguage switching does not work due to the removal of the callback `endClearContext` in `src/commons/sagas/WorkspaceSaga.ts`.

Re-introducing this method is non-trivial as it involves a series of changes that has to be made throughout the project in order to satisfy all the necessary dependencies/ parameters. 

As a point of reference, the relevant changes required can be found under this [commit](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/commit/25166f78f435048817352bc6dd3e8b1ffeca8243).

In addition, `public/index.html` contains the import for scripts for Pyodide.js which acts as the Python backend for the project. See [here](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Pyodide).

