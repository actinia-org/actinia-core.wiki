# Modules and plugins

actinia can be extended with plugins that provide additional API endpoints, processing capabilities and integrations. Each plugin builds on top of actinia-core and may require additional configuration, dependencies or services.
![actinia plugins](images/actinia-diagram.png)
The figure gives a simplified overview of how actinia-core and selected plugins interact.
## Available plugins

The following plugins extend actinia with additional API endpoints, processing capabilities and integrations:

| Plugin                                                                                                    | Description                                           |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [actinia-stac-plugin](https://github.com/actinia-org/actinia-stac-plugin)                                 | Interact with STAC catalogs                           |
| [actinia-example-plugin](https://github.com/actinia-org/actinia-example-plugin)                           | Example plugin and template for building new plugins  |
| [actinia-parallel-plugin](https://github.com/actinia-org/actinia-parallel-plugin)                         | Parallel processing of actinia jobs                   |
| [actinia-cloudevent-plugin](https://github.com/actinia-org/actinia-cloudevent-plugin)                     | CloudEvents integration for actinia processes         |
| [actinia-module-plugin](https://github.com/actinia-org/actinia-module-plugin)                             | Process chain templates and module descriptions       |
| [actinia-satellite-plugin](https://github.com/actinia-org/actinia-satellite-plugin)                       | Efficient satellite data handling                     |
| [actinia-metadata-plugin](https://github.com/actinia-org/actinia-metadata-plugin)                         | Integration with metadata catalogs such as GeoNetwork |
| [actinia-statistic-plugin](https://github.com/actinia-org/actinia-statistic-plugin)                       | Raster and time-series statistics                     |
| [actinia-ogc-api-processes-plugin](https://github.com/actinia-org/actinia-ogc-api-processes-plugin)       | OGC API Processes interface for actinia               |
| [actinia-grassdata-management-plugin](https://github.com/actinia-org/actinia-grassdata-management-plugin) | Management of raster, vector and time-series data     |
| [actinia-tiling-plugin](https://github.com/actinia-org/actinia-tiling-plugin)                             | Data tiling functionality                             |

## Plugin examples and resources

Some repositories provide example request bodies, process chains and test resources that can be useful when working with actinia and its plugins.

- [actinia-parallel-plugin test postbodies](https://github.com/actinia-org/actinia-parallel-plugin/tree/main/test_postbodies) — example request bodies for parallel processing workflows
- [actinia-module-plugin test resources](https://github.com/actinia-org/actinia-module-plugin/tree/main/tests/resources) — examples for process chain templates and module descriptions
- [processing-examples](https://github.com/actinia-org/processing-examples) — general actinia processing examples and workflows

## Core modules and plugin requirements

Plugins require modules and functionality provided by actinia-core. For an overview, see the [actinia-core module documentation](https://github.com/actinia-org/actinia-core/blob/main/src/actinia_core/README.md).

## Related documentation

- [Getting started](Getting-Started)
- [Deployment guide](Deployment)
- [Job queues and workers](actinia-config-options)
