All services are implemented without transactional or other extensions, like WFS-T or WCPS.

## OGC WMS

+ **Status**: Implemented
+ **Code**: `wms`
+ **Supported versions**: 1.0 - 1.3
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (X), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by regular expression matching for WMS_Capabilities or WMT_MS_Capabilities root node.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: Times are not parsed yet
+ **Examples**: http://www.wms.nrw.de/umwelt/forst/hangneigung | http://www.wms.nrw.de/umwelt/boden/stobo | http://www.wms.nrw.de/umwelt/forst/forstamtsgr | http://www.wms.nrw.de/umwelt/gewstat3c | http://www.wms.nrw.de/umwelt/linfos | http://www.wms.nrw.de/umwelt/forst/waldNRW | http://www.wms.nrw.de/umwelt/wasser/wsg | http://www.wms.nrw.de/geobasis/wms_nw_dgk5 | http://www.wms.nrw.de/geobasis/wms_nw_dtk10 

## OGC WMTS

+ **Status**: ToDo
+ **Code**: `wmts`
+ **Supported versions**: 1.0
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file, looking for the namespace URI  and checking the ServiceType tag.
+ **Parser**: SimpleXML, XPath - OWS Common
+ **Known Issues**: You need to specify the Metadata URL, we cannot parse the service URL.
+ **Examples**: http://www.wien.gv.at/wmts/1.0.0/WMTSCapabilities.xml

## OGC WFS

+ **Status**: ToDo
+ **Code**: `wfs`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
+ **Examples**: -

## OGC Catalogue Service (for the Web)

Implementation reads only single queries and their respective responses for individual data sets.

+ **Status**: ToDo
+ **Code**: `csw`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: IMP
+ **Known Issues**: None
+ **Examples**: -

## OGC WCS

+ **Status**: Implemented
+ **Code**: `wcs`
+ **Supported versions**: 1.1 - 2.0.1
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file, looking for the namespace URI  and checking the ServiceType tag.
+ **Parser**: SimpleXML, XPath - OWS Common
+ **Known Issues**: None
+ **Examples**: http://ogi.state.ok.us/geoserver/wcs?REQUEST=GetCapabilities&SERVICE=WCS

## GML

+ **Status**: ToDo
+ **Code**: `gml`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
+ **Examples**: -

## ISO 19119

+ **Status**: ToDo
+ **Code**: `iso19119`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
+ **Examples**: -

## ISO 19115

+ **Status**: ToDo
+ **Code**: `iso19115`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
+ **Examples**: -

## OWS Common

+ **Status**: Implemented
+ **Code**: `ows`
+ **Supported versions**: 1.0 (full), 1.1 (full), 2.0 (partial)
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file and looking for the namespace URI.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: Currently not usable on it's own. Base class for other services.
+ **Examples**: -

## OWS Context

+ **Status**: ToDo
+ **Code**: `owc`
+ **Supported versions**: 1.0
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: None
+ **Examples**: -

## OGC SOS (Sensor Observation Service)

+ **Status**: Implemented
+ **Code**: `sos`
+ **Supported versions**: 1.0
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (Partially), End (Partially), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file, looking for the namespace URI  and checking the ServiceType tag.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: Begin and end times might not parse all types of times of GML.
+ **Examples**: http://weatherstation.cti.ac.at:8080/52nSOSv3_CUAS/sos | http://sdf.ndbc.noaa.gov/sos/server.php | http://fluggs.wupperverband.de/sos/sos | http://sensorweb.demo.52north.org/PegelOnlineSOSv2.1/sos

## KML

+ **Status**: ToDo
+ **Code**: `kml`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: GeoPHP
+ **Known Issues**: None
+ **Examples**: -

## RDF

+ **Status**: ToDo
+ **Code**: `rdf`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: EasyRDF
+ **Known Issues**: None
+ **Examples**: -

## microformats

+ **Status**: Implemented
+ **Code**: `mf2`
+ **Supported versions**: 2.0 (h-geo)
+ **Supported data**: Title (X), Abstract (✓), Keywords (✓), Author (✓), Copyright (✓), License (✓), Begin (X), End (X), Language (X), BBox (✓), Layer-ID (X), Layer-Name (X), Layer-BBox (X)  
h/p-geo, p-latitude, p-longitude (Bounding Box, one or more points are merged to the final BBox); rel=copyright (Copyright), rel=tag (Keywords), rel=contents (Abstract), rel=license (License), rel=author (Author)
+ **Detection by Data**: Supported by (pre-)parsing the data
+ **Parser**: php-mf2
+ **Known Issues**: None
+ **Examples**: http://microformatshiv.com/h-geo.html

## Dublin Core

+ **Status**: ToDo
+ **Code**: `dc`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
+ **Examples**: -
