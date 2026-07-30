# About the project

## The story behind actinia

actinia was created to provide a scalable, efficient and flexible platform for processing complex geospatial data in the cloud. It was originally developed by Sören Gebbert and mundialis (Germany) in 2017, following the growing availability of high-quality Copernicus data. Since then, actinia has evolved to also address data from New Space satellite sensors and other geospatial data sources.

As an open source, cloud-based REST API, actinia enables scalable and distributed high performance processing of raster, vector and time series data. It mainly uses GRASS GIS and GDAL for geospatial computation and provides a modular architecture that can be extended with plugins for functionalities such as metadata catalogue management, STAC support and parallel processing.

actinia is written in Python and can be deployed in cloud environments for scalable and distributed processing. Its REST API supports integration into existing applications and data science workflows, including Jupyter Notebooks and JupyterHub.

actinia is used by:

- companies, organisations and institutions requiring advanced geospatial processing capabilities;
- professionals, analysts and scientists working with satellite imagery, geospatial data and Earth observation;
- developers and engineers looking for a scalable, cloud-based geospatial processing platform;
- corporations, technology companies, startups, governmental and environmental agencies, research institutions and universities.

Its open source nature, high scalability, modular design and broad geospatial processing capabilities make actinia suitable for customised deployments and a wide range of cloud-based geospatial workflows. actinia is a community project of the Open Source Geospatial Foundation (OSGeo.org).

## actinia and openEO

Compared to the [OpenEO API](https://openeo.org/documentation/1.0/developers/api/reference.html) actinia targets a broader range of applications as it includes the entire range of GRASS GIS functionality and more which isn't reflected in the openEO API. The openEO API in turn is generic and not tied to a specific GIS processing software stack. Instead, the openEO API intends to provide a common user interface to various different backends (data processing engines). As a consequence, the openEO API is focussing on earth-observation data and not GIS/RS processing in general, and it does not specify more specialized functionality, even though individual backends are allowed to add more functionality, as long as the interface conforms to openEO specifications.

Here is a short overview of the main differences:

- actinia offerings (overview of [actinia API](https://redocly.github.io/redoc/?url=https://actinia.mundialis.de/api/v3/swagger.json)):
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

## Talks and presentations

2025:
- _Kartierung von Überflutungsgebieten aus Sentinel-1 Radardaten mit Hilfe von actinia_ (Workshop). FOSSGIS 2025, 26-29 March 2025 in Münster, Germany ([abstract](https://pretalx.com/fossgis2025/talk/GUUVFZ/) | [Jupyter notebooks](https://github.com/mundialis/fossgis2025/tree/main/kartierung_von_ueberflutungsgebieten_mit_actinia/notebooks))
- _Neues von actinia - mit Knative weiter wolkenwärts_ (Vortrag). FOSSGIS 2025, 26-29 March 2025 in Münster, Germany ([Slides, Video](https://pretalx.com/fossgis2025/talk/JRW7QT/))

2024:
- Blumentrath, S., Are Antonsen, Y., Widforss, A., Fossli Gjersø, N., Verpe Engeset, R., and Havstad Winsvold, S. (2024): Implementing National Copernicus services for hydrology and natural hazard monitoring at NVE using Open Source tools Apache Airflow and actinia, EGU General Assembly 2024, Vienna, Austria, 14–19 Apr 2024, EGU24-19421, https://doi.org/10.5194/egusphere-egu24-19421.
- _Oberflächenklassifikation aus Luft- und Satellitenbildern mit Hilfe von actinia_ (Workshop). FOSSGIS 2024, 20-23 March 2024 in Hamburg, Germany ([abstract](https://pretalx.com/fossgis2024/talk/GEXUDM/) | [Jupyter notebook](https://github.com/mundialis/fossgis2024/tree/main/notebooks/))

2023:
- Implementing Copernicus services at the (NVE) with Airflow and actinia. Blumentrath, S., FOSS4G Prizren Kosovo 2023. [10.5446/66441](https://doi.org/10.5446/66441) (DOI)
- _Neues von actinia_ (presentation), Tawalika, C. FOSSGIS 2023, Berlin, Germany. [Slides](https://mundialis.github.io/fossgis2023/news-from-actinia/index.html) (use Chromium/Chrome browser)
- _Oberflächenklassifikation aus Luft- und Satellitenbildern mit Hilfe von actinia_ (Workshop). FOSSGIS 2023, Berlin, Germany ([abstract](https://pretalx.com/fossgis2023/talk/review/MTUNHWTJDBQYJEZ3CHTQX7V9XHE78MCD) | [Jupyter notebook](https://github.com/mundialis/fossgis2023/blob/main/notebooks/actinia_Klassifikation.ipynb))
- _Einführung in actinia_ (Workshop). FOSSGIS 2023, Berlin, Germany ([Jupyter notebook](https://github.com/mundialis/fossgis2023/blob/main/notebooks/actinia_fossgis.ipynb))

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
- _Actinia: Cloud based geoprocessing_ (presentation). Neteler, M., Gebbert, S., Tawalika, C., Bettge, A., Benelcadi, H., Löw, F., Adams, T., Paulsen, H.
    - Big Data from Space (BiDS'19) - Turning Data into Insights. 19-21 Feb 2019, Munich, Germany ([paper](https://zenodo.org/record/2631917))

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

Neteler, M., Gebbert, S., Tawalika, C., Bettge, A., Benelcadi, H., Löw, F., Adams, T., Paulsen, H. (2019). Actinia: cloud based geoprocessing. In: Proc. of the 2019 conference on Big Data from Space (BiDS'2019) (pp. 41–44). EUR 29660 EN, Publications Office of the European Union 5, Luxembourg: P. Soille, S. Loekken, and S. Albani (Eds.), https://doi.org/10.5281/zenodo.2631917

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
