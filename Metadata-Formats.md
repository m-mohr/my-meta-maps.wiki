All services are implemented without transactional or other extensions, like WFS-T or WCPS.

## OGC WMS

+ **Status**: Implemented
+ **Code**: `wms`
+ **Supported versions**: 1.0 - 1.3
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (X), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by regular expression matching for WMS_Capabilities or WMT_MS_Capabilities root node.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: -

## OGC WMTS

+ **Status**: ToDo
+ **Code**: `wmts`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## OGC WFS

+ **Status**: ToDo
+ **Code**: `wfs`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## OGC Catalogue Service (for the Web)

Implementation reads only single queries and their repective responses for individual data sets.

+ **Status**: ToDo
+ **Code**: `csw`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: IMP
+ **Known Issues**: None

## OGC WCS

+ **Status**: ToDo
+ **Code**: `wcs`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## GML

+ **Status**: ToDo
+ **Code**: `gml`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## ISO 19119

+ **Status**: ToDo
+ **Code**: `iso19119`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## ISO 19115

+ **Status**: ToDo
+ **Code**: `iso19115`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None

## OWS Common

+ **Status**: Implemented
+ **Code**: `ows`
+ **Supported versions**: 1.0, 1.1
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file and looking for the namespace URI.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: Currently not usable on it's own. Base class for OGC SOS.

## OWS Context

+ **Status**: ToDo
+ **Code**: `owc`
+ **Supported versions**: 1.0
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: None

## OGC SOS (Sensor Observation Service)

+ **Status**: Implemented
+ **Code**: `sos`
+ **Supported versions**: 1.0
+ **Supported data**: Title (✓), Abstract (✓), Keywords (✓), Author (✓), Copyright (X), License (✓), Begin (X), End (X), Language (✓), BBox (✓), Layer-ID (✓), Layer-Name (✓), Layer-BBox (✓)
+ **Detection by Data**: Supported by parsing the XML file and looking for the namespace URI.
+ **Parser**: SimpleXML, XPath
+ **Known Issues**: None

## KML

+ **Status**: ToDo
+ **Code**: `kml`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: GeoPHP
+ **Known Issues**: None

## RDF

+ **Status**: ToDo
+ **Code**: `rdf`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: EasyRDF
+ **Known Issues**: None

## microformats

+ **Status**: Implemented
+ **Code**: `mf2`
+ **Supported versions**: 2.0 (h-geo)
+ **Supported data**: Title (X), Abstract (✓), Keywords (✓), Author (✓), Copyright (✓), License (✓), Begin (X), End (X), Language (X), BBox (✓), Layer-ID (X), Layer-Name (X), Layer-BBox (X)  
h/p-geo, p-latitude, p-longitude (Bounding Box, one or more points are merged to the final BBox); rel=copyright (Copyright), rel=tag (Keywords), rel=contents (Abstract), rel=license (License), rel=author (Author)
+ **Detection by Data**: Supported by (pre-)parsing the data
+ **Parser**: php-mf2
+ **Known Issues**: None

## Dublin Core

+ **Status**: ToDo
+ **Code**: `dc`
+ **Supported versions**: -
+ **Supported data**: -
+ **Detection by Data**: -
+ **Parser**: -
+ **Known Issues**: None
