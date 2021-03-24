# Actinia - The GRASS GIS REST API
Actinia is an open source REST API for scalable, distributed, high performance processing of geographical data that uses GRASS GIS for computational tasks.

It provides a REST API to e.g. process satellite images, time series of satellite images, arbitrary raster data with geographical relations and vector data.

The REST interface allows to access, manage and manipulate the GRASS GIS database via HTTP GET,PUT,POST and DELETE requests and to process raster, vector and time series data located in a persistent GRASS GIS database. Actinia allows the processing of cloud based data, for example all Landsat 4-8 scenes as well as all Sentinel2A scenes in an ephemeral databases. The computational results of ephemeral processing are available via object storage as GeoTIFF files.

## Tutorial

See "A gentle introduction to actinia", https://neteler.gitlab.io/actinia-introduction/

## How to contribute

Please see [CONTRIBUTING.md](https://github.com/mundialis/actinia_core/blob/master/CONTRIBUTING.md)

## Actinia REST API documentation
Actinia is fully documented using the OpenAPI standard [1], better known as swagger [2]. The full API documentation is available on the mundialis testing environment here: [API Docs](https://actinia.mundialis.de/api_docs/).

The JSON definition of the API can be accessed [here](https://actinia.mundialis.de/latest/swagger.json).
The petstore swagger UI creator [3] can be used to show all available REST API calls and all response models in a convenient way.

For the releases and changelog, see https://github.com/mundialis/actinia_core/releases

## Links:
[1]	https://www.openapis.org/

[2]	https://swagger.io

[3]	https://petstore.swagger.io
