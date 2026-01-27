# Actinia - The GRASS GIS REST API
Actinia is an open source REST API for scalable, distributed, high performance processing of geographical data that mainly uses GRASS GIS for computational tasks.

It provides a REST API to e.g. process satellite images, time series of satellite images, arbitrary raster data with geographical relations and vector data.

The REST interface allows to access, manage and manipulate the GRASS GIS database via HTTP GET,PUT,POST and DELETE requests and to process raster, vector and time series data located in a persistent GRASS GIS database. Actinia allows the processing of cloud based data, for example all Landsat 4-8 scenes as well as all Sentinel-2 scenes in an ephemeral databases. The computational results of ephemeral processing are available via object storage as GeoTIFF files.

See also [actinia overview](https://github.com/actinia-org#overview)

## What does actinia mean?

Actinia is a beautiful sea creature and a genus of sea anemones in the family Actiniidae (see https://en.wikipedia.org/wiki/Actinia). While the sea creature is filtering the sea water, the [actinia geoprocessing platform](https://actinia.mundialis.de/) filters in large data oceans.

## Components of actinia

See [Components of actinia](https://actinia-org.github.io/actinia-introduction/2_concepts/)

## Tutorials

a) Actinia Documentation, Tutorial and Examples: Actinia - The GRASS GIS REST API, https://actinia.mundialis.de/tutorial/index.html

b) "A gentle introduction to actinia", https://neteler.gitlab.io/actinia-introduction/ (author: Markus Neteler, mundialis GmbH & Co. KG, Bonn):
- This workshop introduces actinia and has a more detailed chapter about ace - the actinia command execution.

c) "A gentle introduction to actinia", https://mmacata.github.io/actinia-introduction/ (authors: Markus Neteler, Carmen Tawalika, Anika Weinmann, Guido Riembauer, mundialis GmbH & Co. KG, Bonn):
- This workshop focuses more on the "bare" HTTP API from actinia and extended excercises. It is a fork of https://neteler.gitlab.io/actinia-introduction. 

d) Jupyter Notebook to explore basic API calls: https://github.com/acoiman/actinia_jupyter (authors: Abraham Coiman)



## How to contribute

Please see [CONTRIBUTING.md](https://github.com/actinia-org/actinia-core/blob/main/CONTRIBUTING.md)

## Actinia REST API documentation
Actinia is fully documented using the OpenAPI standard [1], better known as swagger [2]. The full API documentation is available on the mundialis testing environment here: [API Docs](https://actinia.mundialis.de/api_docs/).

The JSON definition of the API can be accessed [here](https://actinia.mundialis.de/latest/swagger.json).  
A more interactive API documentation generated with Redoc [3] from the OpenAPI definitions can be viewed [here](https://redocly.github.io/redoc/?url=https://actinia.mundialis.de/latest/swagger.json).  
Also, the petstore swagger UI creator [4] can be used to show all available REST API calls and all response models in a convenient way.

For the releases and changelog, see https://github.com/actinia-org/actinia-core/releases

## Actinia modules: integration of GRASS GIS core and addons functionality

In general, all GRASS GIS modules and addons (official and self-developed) can be used in actinia.

Here a small subset of possible modules on our demo instance (login: `demouser` / `gu3st!pa55w0rd`):

https://actinia.mundialis.de/api/v3/modules

Some certain modules provide dedicated functionality for actinia itself:

- https://github.com/actinia-org/importer (wrapper to import data inside a process chain, see ["Import and Export"](https://actinia.mundialis.de/tutorial/tutorial_process_chain.html) )
- https://github.com/actinia-org/exporter (wrapper to export data inside a process chain, see ["Import and Export"](https://actinia.mundialis.de/tutorial/tutorial_process_chain.html) )


## Actinia and openEO

Compared to the [OpenEO API](https://openeo.org/documentation/1.0/developers/api/reference.html) actinia targets a broader range of applications as it includes the entire range of GRASS GIS functionality and more which isn't reflected in the openEO API. The openEO API in turn is generic and not tied to a specific GIS processing software stack. Instead, the openEO API intends to provide a common user interface to various different backends (data processing engines). As a consequence, the openEO API is focussing on earth-observation data and not GIS/RS processing in general, and it does not specify more specialized functionality, even though individual backends are allowed to add more functionality, as long as the interface conforms to openEO specifications.

Here a short illustration of some differences:

- actinia offerings (overview of [actinia API](https://redocly.github.io/redoc/?url=https://actinia.mundialis.de/latest/swagger.json)):
    - in addition to openEO: access to 500+ GRASS GIS modules via [/grass_modules](https://redocly.github.io/redoc/?url=https://actinia.mundialis.de/api/v3/swagger.json#tag/Module-Management/paths/~1grassmodules/get) endpoint:
        - list of allowed modules for a user: https://actinia.mundialis.de/api/v3/grass_modules (user: `demouser`, password: `gu3st!pa55w0rd`). Possible to combine are [full GRASS GIS command list](https://grass.osgeo.org/grass-stable/manuals/full_index.html) plus selected addons (Sentinel related and more).
    - optionally: user-defined process chains based on Python, C, etc. commands

- openeo-grassgis-driver offerings
    - [openEO compliant](https://openeo.mundialis.de/api/v1.0/) functionality for raster, vector, time series processing, and more
    - if the openEO use cases fit and are sufficient (mainly processing and analysis of earth observation data) and if the concept of data cubes fits well to the data to be processed, then using the openEO API might be a better approach because of interchangeability.
    - benefit for the user is to use a standard API:
      - no research / implementation of multiple proprietary API specifications
      - out-of-the-box usage of multiple backends and various clients
      - a generic [openEO python client](https://github.com/Open-EO/openeo-python-client) is available to easily create more complex process graphs
      - a generic [openEO web editor](https://github.com/Open-EO/openeo-web-editor) is available, providing a graphical user interface to openEO backends
    - benefit for platform operators might be easier error handling for multiple backends / clients although most likely experts of the specific implementations are needed
    - disadvantage for platform operators is that an additional layer is added on top of the actual data processing engine which makes debugging more difficult


## Actinia deployment

### Docker

Actinia requires a running ~~redis~~ valkey database, which can be easily deployed together with actinia. For a quick and straightforward deployment, navigate to the `actinia_core/docker` directory and run 
```
docker-compose -f docker-compose.yml build  # you can also specify the desired actinia version in the docker-compose.yml

docker-compose -f docker-compose.yml up 
# or in detached mode:
docker-compose -f docker-compose.yml up -d
```

For more information see https://github.com/actinia-org/actinia-core/tree/main/docker#readme

### helm chart

Actinia can also be installed in kubernetes or openshift via a **helm chart**: https://github.com/actinia-org/helm-charts/tree/main/charts/actinia

### pip and PyPI (Python Package Index)

Actinia can also be installed with

`pip install actinia-core`

from PyPI at https://pypi.org/project/actinia-core/

However, it requires more incl. the installation of a ~~redis~~ valkey server.

For a full installation procedure, see e.g.

https://github.com/OSGeo/OSGeoLive/blob/master/bin/install_actinia.sh

along with the needed configuration file:

https://github.com/OSGeo/OSGeoLive/tree/master/app-conf/actinia

For the actinia plugins on PyPI, see https://pypi.org/search/?q=actinia

### Software Bill Of Materials (SBOM)

We use [sbom-action](https://github.com/anchore/sbom-action) which automatically uploads SBOMs as release assets.

## Q&A using actinia

### Q: For longer running processes, it would be nice if actinia could send a signal "Done"

Answer: While actinia does not send a signal on finished processing, a webhook can be used. See: https://github.com/actinia-org/actinia-core/blob/main/scripts/webhook-server

See also the related test: https://github.com/actinia-org/actinia-core/blob/main/tests/test_webhook.py

### Q: How to manage central, persistent data as superadmin (via API?)

Answer: In general it is not recommended to create the shared data pool via API. By design the persistent DB is not editable via API and often mounted read-only, so that no data loss can occur. There are different options:

- If it is a basic docker on a server deployment, the data storage might be mounted and data edited directly with GRASS GIS
- If it is a kubernetes deployment or similar, it is possible to create the data pool with a so-called init container, example can be seen [here](https://github.com/actinia-org/helm-charts/blob/main/charts/actinia/templates/statefulset.yaml#L25-L44)
- As mapsets are shared amongst groups, if all users are in the same group, the API can be used to edit the user database.

### Q: What makes actinia unique? 

Answer: actinia 's uniqueness lies in its cloud-based, open source REST API that
enables scalable and distributed high performance processing of
geospatial data. Its integration with GRASS GIS and GDAL for
computational tasks and its ability to process a wide range of
geospatial data, including satellite imagery and time series, sets it
apart. Its modular design with plug-ins for various functionalities such
as metadata catalogue management and parallelization further enhances
its advantages.

### Q: Why should a person choose actinia over its competitors? 

Answer: A person should choose actinia for its:
- High scalability and performance in cloud environments.
- Open source nature, providing flexibility and community support.
- Advanced geospatial processing capabilities, including satellite image processing and time series analysis.
- Modular architecture that allows for customised deployments.
- Integration capabilities with Jupyter Notebooks and Hub for ease of use in data science workflows.

### Q: How would you describe your primary audience? 

Answer: The primary audience for actinia includes
- Companies, organisations and institutions requiring advanced geospatial processing capabilities in cloud environments.
- Professionals working with satellite imagery and geospatial data.
- Geospatial and Earth observation analysts and scientists.
- Developers and engineers looking for a scalable, cloud-based geospatial processing platform.

### Q: What is the story behind actinia? 

Answer: The story behind actinia revolves around the need for a scalable,
efficient, and flexible platform for processing complex geospatial data
in the cloud. Originally developed by [Sören Gebbert](https://github.com/huhabla/) and
[mundialis](https://actinia.mundialis.de/) (Germany) in 2017 in the wake
of high-quality data from the Copernicus program, it has since evolved
into a tool that also addresses data offerings from New Space satellite
sensors. Actinia aims to harness the power of cloud computing and open
source software to bring advanced geospatial processing capabilities to
a wide range of users. It is a community project of the Open Source
Geospatial Foundation (OSGeo.org).

### Q: Which are the primary technologies used for building actinia? 

Answer: The primary technologies used in building actinia include:
- actinia is written in Python.
- actinia uses mainly GRASS GIS and GDAL for geospatial data processing.
- for deployment, cloud computing technologies are used for scalability and distributed processing.
- REST API for easy integration and accessibility.
- various actinia plugins for extended functionalities like OGC-CSW, STAC support, and parallel processing techniques.

### Q: Who are some of the biggest customers of actinia? 

Answer: While specific customer names are not provided, actinia 's biggest
customers are:
- Large corporations in sectors like telecommunication, supply chain management, urban planning, and environmental management that rely on geospatial data.
- Tech companies and startups needing a robust, scalable platform for geospatial data processing in their products or services.
- International, governmental and environmental agencies requiring advanced geospatial data analysis.
- Research institutions and universities engaged in geographical and environmental studies.


## actinia presentations and workshops
2025:
- _Kartierung von Überflutungsgebieten aus Sentinel-1 Radardaten mit Hilfe von actinia_ (Workshop). FOSSGIS 2025, 26-29 March 2025 in
Münster, Germany ([abstract](https://pretalx.com/fossgis2025/talk/GUUVFZ/) | [Jupyter notebooks](https://github.com/mundialis/fossgis2025/tree/main/kartierung_von_ueberflutungsgebieten_mit_actinia/notebooks))
- _Neues von actinia - mit Knative weiter wolkenwärts_ (Vortrag). FOSSGIS 2025, 26-29 March 2025 in
Münster, Germany ([Slides, Video](https://pretalx.com/fossgis2025/talk/JRW7QT/))

2024:
- Blumentrath, S., Are Antonsen, Y., Widforss, A., Fossli Gjersø, N., Verpe Engeset, R., and Havstad Winsvold, S. (2024): Implementing National Copernicus services for hydrology and natural hazard monitoring at NVE using Open Source tools Apache Airflow and actinia, EGU General Assembly 2024, Vienna, Austria, 14–19 Apr 2024, EGU24-19421, https://doi.org/10.5194/egusphere-egu24-19421.
- _Oberflächenklassifikation aus Luft- und Satellitenbildern mit Hilfe von actinia_ (Workshop). FOSSGIS 2024, 20-23 March 2024 in Hamburg, Germany ([abstract](https://pretalx.com/fossgis2024/talk/GEXUDM/) | [Jupyter notebook](https://github.com/mundialis/fossgis2024/tree/main/notebooks/))

2023:
- Implementing Copernicus services at the (NVE) with Airflow and actinia. Blumentrath, S., FOSS4G Prizren Kosovo 2023. [10.5446/66441](https://doi.org/10.5446/66441) (DOI)
- _Neues von actinia_ (presentation), Tawalika, C. FOSSGIS 2023, Berlin, Germany. [Slides](https://mundialis.github.io/fossgis2023/news-from-actinia/index.html) (use Chromium/Chrome browser)
- _Oberflächenklassifikation aus Luft- und Satellitenbildern mit Hilfe von actinia_ (Workshop). FOSSGIS 2023, Berlin, Germany ([abstract](https://pretalx.com/fossgis2023/talk/review/MTUNHWTJDBQYJEZ3CHTQX7V9XHE78MCD) | [Jupyter notebook](https://github.com/mundialis/fossgis2023/blob/main/notebooks/actinia_Klassifikation.ipynb))
- *Einführung in actinia* (Workshop). FOSSGIS 2023, Berlin, Germany ([Jupyter notebook](https://github.com/mundialis/fossgis2023/blob/main/notebooks/actinia_fossgis.ipynb))


2022:
- _A gentle introduction to actinia: geoprocessing in the cloud_ (workshop), Tawalika, C., Neteler, M. FOSS4G 2022, Florence, Italy. [Slides](https://actinia-org.github.io/actinia-core/) (use Chromium/Chrome browser)
- _News from actinia - let's STAC!_ (presentation), Tawalika, C., Herrera Maldonado, J.A., FOSS4G 2022, Florence, Italy. [Slides](https://mundialis.github.io/foss4g2022/news-from-actinia/index.html) (use Chromium/Chrome browser)
- _Neues von actinia_ (presentation), Tawalika, C. FOSSGIS 2022, Marburg, Germany. Online. [Slides](https://mundialis.github.io/fossgis2022/news-from-actinia/index.html) (use Chromium/Chrome browser)
- _STAC und openEO in der Praxis: Integration in actinia_ (presentation), Tawalika, C. FOSSGIS 2022, Marburg, Germany. Online. [Slides](https://mundialis.github.io/fossgis2022/stac-openeo-actinia/index.html) (use Chromium/Chrome browser)

2021:
- _News from actinia_ (presentation), Tawalika, C. FOSS4G 2021, Buenos Aires, Argentina. Online, [video](https://www.youtube.com/watch?v=JopHVkK5Kfo)
- _A gentle introduction to actinia: geoprocessing in the cloud_ (workshop), Tawalika, C. FOSS4G 2021, Buenos Aires, Argentina. Online, [material](https://mmacata.github.io/actinia-introduction/)
- _actinia: geoprocessamento nel cloud_ (workshop in italiano), Neteler, M., supported by Delucchi, L.
    - Corsi GEAM e GFOSS 2020-2021, Italy, March 12, 2021, 2:30-6:30 p.m., online, [material](https://apps.mundialis.de/workshops/actinia2021/), [video](https://www.youtube.com/watch?v=7932Yytnknc)

2020:
- _Geoprocessing in the cloud with actinia_ (presentation), Neteler, M.
    - DOI Open Source Geospatial Meeting, USA, October 29, 2020 7:00-8:00 p.m., online
- _actinia: geoprocessing in the cloud_ (presentation), Neteler, M.
    - FOSDEM 2020 Feb. 2020, [video](https://archive.fosdem.org/2020/schedule/event/actinia_geoprocessing_in_the_cloud/)

2019:
- _Die Open Source Geoprozessierungsplattform actinia_ (presentation). Neteler, M.
    - Neue Perspektiven der Erdbeobachtung, 2. Symposium zur angewandten Satellitenerdbeobachtung, 12.-13. Nov. 2019, Köln, Germany
- _GRASS GIS in the cloud: actinia geoprocessing_ (presentation). Tawalika, C., Neteler, M.
    - FOSS4G 2019, Aug. 2019, Bucharest, Romania ([slides](https://mundialis.github.io/foss4g2019/) and [video](https://media.ccc.de/v/bucharest-229-grass-gis-in-the-cloud-actinia-geoprocessing))
- _Cloud based processing of geo and Earth observation data_ (workshop), Neteler, M.
    - GeoSTAT 2019, Sep 2019, Münster, Germany
- _Actinia: Cloud based geoprocessing_ (presentation). Neteler, M., Gebbert, S., Tawalika, C., Bettge, A., Benelcadi, H., Löw, F., Adams, T., Paulsen, H.
    - Big Data from Space (BiDS'19) - Turning Data into Insights. 19-21 Feb 2019, Munich, Germany ([paper](https://zenodo.org/record/2631917)

2018:
- _Actinia Open Source – geoprocessing in the cloud_ (presentation), Adams, T.
    - FOSS4G 2018, Aug. 2018, Dar es Salaam, Tanzania

2017:
- _Processing and spatial analysis of multi-temporal remote sensing data_ (presentation), M. Neteler, C. Tawalika, T. Adams, H. Paulsen
   - Feld-Phänotypisierung - Merkmale von oben messen, 27. - 29. Juni 2017
- _actinia – API zur Prozessierung von Copernicus-Daten_ (presentation), T. Adams.
   - GeoIT round table, June 2017

## Citing actinia

### Overview article

Neteler, M., Gebbert, S., Tawalika, C., Bettge, A., Benelcadi, H., Löw, F., Adams, T., Paulsen, H. (2019). Actinia: cloud based geoprocessing. In: Proc. of the 2019 conference on Big Data from Space (BiDS’2019) (pp. 41–44). EUR 29660 EN, Publications Office of the European Union 5, Luxembourg: P. Soille, S. Loekken, and S. Albani (Eds.), [https://doi.org/10.5281/zenodo.2631917](https://doi.org/10.5281/zenodo.2631917)

### OSGeo community project page

actinia at OSGeo: https://www.osgeo.org/projects/actinia/

### actinia server

https://actinia.mundialis.de/

### Software citation
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5879231.svg)](https://doi.org/10.5281/zenodo.5879231)

If you use this software, please cite it properly, depending on the version you use:

- Tawalika, C., Weinmann, A., Riembauer, G., Metz, M., Haas, J., Jansen, M., Herrera Maldonado, J. A., Gebbert, S., Neteler, M., Mawad, M., & Pesek, O. (2026). actinia-core (7.0.2). Zenodo. https://doi.org/10.5281/zenodo.5879231
- Tawalika, Carmen, Weinmann, Anika, Riembauer, Guido, Metz, Markus, Haas, Julia, Jansen, Marc, Herrera Maldonado, Jorge A., Gebbert, Sören, & Neteler, Markus. (2022). actinia-core (3.0.0). Zenodo. https://doi.org/10.5281/zenodo.5865317
- Tawalika, Carmen, Weinmann, Anika, Riembauer, Guido, Metz, Markus, Haas, Julia, Jansen, Marc, Gebbert, Sören, & Neteler, Markus. (2021). actinia-core (2.0.0). Zenodo. https://doi.org/10.5281/zenodo.5865265
- Gebbert, Sören, Tawalika, Carmen, Weinmann, Anika, Riembauer, Guido, Metz, Markus, Jansen, Marc, & Neteler, Markus. (2021). actinia-core (1.0.0). Zenodo. https://doi.org/10.5281/zenodo.5864848

## actinia Project Steering Committee (PSC)

The actinia Project Steering Committee (PSC) is the official managing body of actinia and is responsible for setting overall project direction. The committee is drawn from the actinia community and is based on merit and interest. 

- Anika Weinmann ([mundialis](https://www.mundialis.de/en/team-mundialis/))
- Carmen Tawalika ([mundialis](https://www.mundialis.de/en/team-mundialis/))
- Markus Neteler ([OSGeo](https://wiki.osgeo.org/wiki/Markus_Neteler); [mundialis](https://www.mundialis.de/en/neteler/))

[Contact us](https://www.mundialis.de/en/contact/)!

## Links:
[1]	https://www.openapis.org/

[2]	https://swagger.io

[3]     https://redocly.github.io/redoc/

[4]	https://petstore.swagger.io
