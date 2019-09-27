Each module depends on one or more lower level modules. Below is a high-level description of the most important classes.

## Geo

At the very core of the system is the [Geo](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Modules/Geo) module which contains numerous classes to manipulate geographic information.

### Entities
* `GeoTimezoneInfo` Olson or Windows set of time conversion rules (ex: Eastern Standard Time)
* `GeoCountryInfo` Immutable metadata about a world recognized country (ex: United States)
* `GeoRegionInfo` Details of first level political regions within a country (ex: Maryland)

### Geography
* `GeoDistance` - Represents and calculates the distance between two or more geographic points
* `GeoPosition` - Contains the data to describe and document a single point in space/time
* `GeoPolitical` - Consolidates assignment of logical (non-physical) geographic attributes

## Ortho

Getting data in and out of the system is handled by the [Ortho](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Modules/Orth) module which loads and saves common geographical file formats.

* `GpxFileReader` - Reads and parses the information contained in GPX track files
* `GpxFileWriter` - Persists a set of geographical information into a GPX track file
* `KmlFileWriter` - Converts and saves information into the format used by Google Earth
* `XlsFileReader` - Wraps 3rd party functionality to read and parse Excel file formats

## Carto

The [Carto](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Modules/Carto) module is utilized to generalize, encapsulate and consolidate geographic place data from multiple internal and external data sources.

* `CartoPlaceInfo` - Aggregates all available data in a single common entity
* `CartoPlaceData` - Represents data retrieved from Google Places API
* `CartoPlaceSheetData` - Represents data loaded from the Excel repository

## Topo

Data representing a set of geographic points is managed by the [Topo](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Modules/Topo) module and is used primarily for manipulating GPX track file data.

* `TopoStats` Process and holds the aggregated data about a GPX track
* `TopoTrailInfo` The root entity for the data contained within a GPX file 
* `TopoTrackInfo` GPX files contain one or more tracks
* `TopoPointInfo` A single point contains within a track

