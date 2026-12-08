# Plausible Lives

Plausible Lives is an exploratory QLab research project at Queen's University
Belfast. It studies how structured data, local language models and explicit
constraints can represent fictional life scenarios and help compare their
outcomes under stated assumptions.

The parcel study uses WorkSpec to check what happens over time. The data-model
and content-generation studies test which facts can be represented and whether
model output meets the format and reference rules. A valid document can still
be incomplete or implausible.

## Read the experiments

- [WorkSpec parcel and repair studies](experiments/workspec/README.md)
- [General data model](experiments/general-data/README.md)
- [AI content generation](experiments/content-generation/README.md) and [trial results](experiments/content-generation/RESULTS.md)
- [Research aims](docs/project-overview.md), [proposed architecture](docs/research-architecture.md) and [experiment log](docs/experiment-log.md)

## Run the deterministic checks

From the repository root with Node.js 18 or later:

```sh
npm --prefix experiments/workspec/parcel-workflow ci
node --test experiments/general-data/model.test.cjs \
  experiments/content-generation/generation.test.cjs \
  experiments/workspec/ollama-repair/repair.test.cjs
npm --prefix experiments/workspec/parcel-workflow test
```

These checks use fixtures and the pinned WorkSpec command-line tool. The live
generation and repair experiments use a separate local Ollama installation.

## Licence

Original code and documentation by Michael Cheung are available under the
[MIT licence](LICENSE). WorkSpec 1.2.5 is installed separately. Its npm package
declares AGPL-3.0 and links to the [Universal Automation Wiki source repository](https://github.com/JamieM0/uaw).
Third-party software and reference material retain their own terms.
