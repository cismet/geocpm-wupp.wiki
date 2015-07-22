The OAB_FolderGeoCPMImportTransformer is able to create GeoCPM Projects from folders. It assumes a specific structure of a GeoCPM Import Project.

![GeoCPM Folder Structure v1]( https://raw.githubusercontent.com/wiki/cismet/geocpm-wupp/geocpm-folder-structure-v1.png)

The root folder contains all the content of this particular GeoCPM Project. It must contain a ``projekt.info`` file with metadata. Any folder within the root folder is considered a condition or measurement to be processed (except the ``import_out`` folder which might be used for result output). Every condition or measurement folder must contain a ``zm.info`` file with metadata. Any folder within a condition or measurement folder is considered a calculation folder to be processed. Every calculation folder must contain a ``berechnung.info`` file with metadata. A calculation folder is considered to contain the ``GeoCPM.ein`` and ``GeoCPMSubInfo.aus`` files as well as exactly one folder containing the ``GeoCPMInfo.aus``, ``GeoCPMMax.aus`` and ``ResultsElements.aus`` files.

## projekt.info
- geocpm.projekt.gep.name=\<catchment name\> ``mandatory``
- geocpm.projekt.name=\<project name\> ``mandatory``
- geocpm.projekt.beschreibung=\<project description\> ``optional``
- geocpm.projekt.wms.baseurl=\<wms base url\> ``optional``
- geocpm.projekt.auftragnehmer=\<contractor\> ``optional``

## zm.info
- geocpm.projekt.zm.name=\<condition/measurement name\> ``mandatory``
- geocpm.projekt.zm.typ=\<condition/measurement type\> ``mandatory, one of (Ist, Prognose, Sanierung)``
- geocpm.projekt.zm.beschreibung=\<condition/measurement description\> ``optional``

## berechnung.info
- geocpm.projekt.zm.berechnung.zr.startzeit=\<starttime of interval for visualisation timeseries in minutes\> ``mandatory``
- geocpm.projekt.zm.berechnung.zr.endzeit=\<endtime of interval for visualisation timeseries in minutes\> ``mandatory``
- geocpm.projekt.zm.berechnung.zr.anzahlSchritte=\<number of steps for visualisation timeseries, at least 2\> ``mandatory``