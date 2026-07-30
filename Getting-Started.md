# Getting started

This page helps you get familiar with actinia, explore its API and choose a suitable deployment option.

## Learn actinia

The following resources provide an introduction to actinia and its main concepts:

- [actinia documentation, tutorials and examples](https://actinia.mundialis.de/tutorial/index.html)
- [A gentle introduction to actinia](https://neteler.gitlab.io/actinia-introduction/) — present a detailed chapter about the actinia command execution(ace)
- [A gentle introduction to actinia](https://mmacata.github.io/actinia-introduction/) — an introduction to the HTTP API with extended exercises
- [Jupyter Notebook examples](https://github.com/actinia-org/actinia-jupyter) — basic API calls in Jupyter Notebooks

For an overview of the main concepts and components, see [Components of actinia](https://actinia-org.github.io/actinia-introduction/2_concepts/).

## Explore the API

actinia is documented using the [OpenAPI](https://www.openapis.org/) standard, also known as [swagger](https://swagger.io). The API documentation describes the available endpoints, request parameters and response models.

- [API documentation](https://actinia.mundialis.de/api_docs/)
- [OpenAPI definition](https://actinia.mundialis.de/api/v3/swagger.json)
- [Interactive Redoc documentation](https://redocly.github.io/redoc/?url=https://actinia.mundialis.de/api/v3/swagger.json)
- [Petstore swagger UI](https://petstore.swagger.io) — can be used to show all available REST API calls and all response models in a convenient way.

The latest releases and changelog are available in the [actinia-core releases](https://github.com/actinia-org/actinia-core/releases).

## Explore available modules

actinia provides access to GRASS GIS modules and addons through its REST API. The available modules depend on the actinia installation and the permissions assigned to the user.

A selection of modules available on the demo instance can be explored here:

- [Available modules on the demo instance](https://actinia.mundialis.de/api/v3/modules) (user: `demouser`, password: `gu3st!pa55w0rd`)

Some modules provide dedicated functionality for actinia process chains:

- [actinia importer](https://github.com/actinia-org/importer) — import data within a process chain
- [actinia exporter](https://github.com/actinia-org/exporter) — export data from a process chain

For more information about process-chain templating, see the [actinia-module-plugin documentation](https://github.com/actinia-org/actinia-module-plugin/blob/main/actinia-module.md).
For plugin-specific examples and process chain resources, see [Plugin examples and resources](actinia-and-plugins#plugin-examples-and-resources).

## Choose a deployment option

actinia can be deployed in different ways depending on your environment and requirements:

- [Docker](Deployment#docker) — recommended for a quick local or server-based setup
- [Helm](Deployment#helm-chart) — suitable for Kubernetes or OpenShift deployments
- [pip and PyPI](Deployment#pip-and-pypi) — suitable for custom Python-based installations

For configuration details after deployment, see:

- [Authentication](Authentication-configurations)
- [Job queues and workers](actinia-config-options)