# Khonsu Example

This repository is a consumer of `@modelware/khonsu-method@^1.0.0`. It uses the packaged Khonsu modeling method and its OML vocabularies, Markdown editors, and code generators.

## Selene power-subsystem model

The example models Selene's lunar-rover power subsystem, including its solar array, battery, power distribution unit, requirements, stakeholders, and traceability links. The project-specific OML sources are under `src/oml/example.com/khonsu-example`.

## Setup

Start a local Verdaccio registry listening at `http://localhost:4873`, then run this from the repository root to install the method dependency:

```sh
oml install -r http://localhost:4873
```

## Markdown editors

The Markdown editor pages are in `src/md`:

- `Components.md`
- `Concerns.md`
- `Requirements.md`
- `Stakeholders.md`

Open a page in the OML Markdown editor/preview to work with its model-backed editor.

## Generate the requirements traceability matrix

The `rtm` code-generation configuration is defined in `src/oml/example.com/khonsu-example/codegen.oml` and extends the traceability specification supplied by the installed method package.

In VS Code, open the Command Palette, select **Run Codegen**, and choose **rtm**. The generated matrix is written to `build/docs/RequirementsTraceabilityMatrix.md`.
