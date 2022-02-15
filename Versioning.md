# Versioning

## TODOs by actinia-core MAJOR version change

Update order of scientific authors in CITATION.cff

## TODOs by actinia-API MAJOR version change


You have to change the major version number in the actinia URL e.g.
`https://actinia.mundialis.de/api/v2` to `https://actinia.mundialis.de/api/v3`.
This has to be done in diffenet repositories. Many of these repositiores are are listed in the following.


### [actinia-core](https://github.com/mundialis/actinia_core)

You can make the changes via a script by running:
```
(cd scripts/ && bash update_major_version.sh <OLD_VERSION> <NEW_VERSION>)
```
This should change the below listed files. You can also compare the changes
with the [PR](https://github.com/mundialis/actinia_core/pull/296).
* [README](https://github.com/mundialis/actinia_core/blob/main/README.md)
* source code:
  * [API Version](https://github.com/mundialis/actinia_core/blob/main/src/actinia_core/core/common/app.py#L105)
  * [Change version in hint](https://github.com/mundialis/actinia_core/blob/main/src/actinia_core/version.py#L161)
  * [Create a new hint for old version](https://github.com/mundialis/actinia_core/blob/main/src/actinia_core/version.py#L148-L162)
* docker setup:
  * [docker-README](https://github.com/mundialis/actinia_core/blob/main/docker/README.md)
  * [create-docs script](https://github.com/mundialis/actinia_core/blob/main/docker/create-docs.sh#L19)
* [VScode Debugging](https://github.com/mundialis/actinia_core/blob/main/.vscode/launch.json#L20)
* tutorials in docs folder:
  * [installation tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/installation.md)
  * [data access tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/tutorial_data_access.md)
  * [Landsat NDVI tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/tutorial_landsat_ndvi.md)
  * [Process Chain tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/tutorial_process_chain.md)
  * [Sentinel-2 NDVI tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/tutorial_sentinel2_ndvi.md)
  * [STRDS sampling tutorial](https://github.com/mundialis/actinia_core/blob/main/docs/docs/tutorial_strds_sampling.md)
* [logging README](https://github.com/mundialis/actinia_core/blob/main/logging.md)
* scripts:
  * [scripts README](https://github.com/mundialis/actinia_core/blob/main/scripts/README.md)
  * [actinia benchmarking](https://github.com/mundialis/actinia_core/blob/main/scripts/actinia-bench)
  * [curl commands](https://github.com/mundialis/actinia_core/blob/main/scripts/curl_commands.sh)


### [actinia API docs](https://github.com/mundialis/actinia-api)
Does not need to be adjusted here, since `URL_PREFIX` is used.


### [ACE](https://github.com/mundialis/ace)

* [ACE html page](https://github.com/mundialis/ace/blob/master/ace.html#L45)
* [example in python file](https://github.com/mundialis/ace/blob/master/ace.py#L188)
* ([the default value for `ACTINIA_VERSION`](https://github.com/mundialis/ace/blob/master/ace.py#L221) can be adjusted but ist not needed)

example [PR](https://github.com/mundialis/ace/pull/8)


### actinia Plugins

#### [actinia-satellite-plugin](https://github.com/mundialis/actinia_satellite_plugin)
Does not need to be adjusted here, since `URL_PREFIX` is used.


#### [actinia-statistic-plugin](https://github.com/mundialis/actinia_statistic_plugin)
Does not need to be adjusted here, since `URL_PREFIX` is used.


#### [actinia-metadata-plugin](https://github.com/mundialis/actinia-metadata-plugin)
* [example in README](https://github.com/mundialis/actinia-metadata-plugin/blob/main/docker/README.md?plain=1#L124)

example [PR](https://github.com/mundialis/actinia-metadata-plugin/pull/6)


#### [actinia-gdi](https://github.com/mundialis/actinia-module-plugin)
* [example in README](https://github.com/mundialis/actinia-module-plugin/blob/main/docker/README.md?plain=1#L12)


#### [actinia-module-plugin](https://github.com/mundialis/actinia-module-plugin)
You can make the changes via a script by running:
```
(bash update_actinia_core_major_version.sh <OLD_VERSION> <NEW_VERSION>)
```
You can compare the changes with the old [PR](https://github.com/mundialis/actinia-module-plugin/pull/19).


#### [actinia-stac-plugin](https://github.com/mundialis/actinia-stac-plugin)
Does not need to be adjusted here, since `URL_PREFIX` is used.


### actinia-assets
You can make the changes via a script by running:
```
(bash update_actinia_core_major_version.sh <OLD_VERSION> <NEW_VERSION>)
```
You can compare the changes with the old PR \#143.


### [helm-charts](https://github.com/mundialis/helm-charts)
You can make the changes via a script by running:
```
(bash update_actinia_core_major_version.sh <OLD_VERSION> <NEW_VERSION>)
```
You can compare the changes with the old [PR](https://github.com/mundialis/helm-charts/pull/21).


### QGIS Plugin

* [default settings 1](actinia_connector/gui/step_01_proj_settings.py#L271)
* [default settings 2](actinia_connector/gui/step_01_proj_settings.py#L205)
* [test PC - README](test_pcs/README.md#L10)

You can compare the changes with the old PR \#6.
