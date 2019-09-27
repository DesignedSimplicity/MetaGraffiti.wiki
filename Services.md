The [Administration Portal](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/Documentation/Admin/README.md) creates a number of user experiences which require an orchestrated interaction of both internal and external services to create a fully populated entity for persistence in the repository.

### Externals

The *Google Maps API* is leveraged to source much of the required geographical metadata. These are wrapped by a set of services and models so they conform to the naming conventions and patterns of the MetaGraffiti Framework. Other 3rd party dependencies can be added within [this service namespace](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Services/External) as necessary.

## [TopoTrailService](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/MetaGraffiti.Base/Services/TopoTrailService.cs)

Consolidates the majority of services into the primary workflow of the application. This services loads all of the track data published in the repository and augments it with the related place data resulting in a holistic geographical view of the positional data in the context of our geopolitical world view.

![Topo Track Trail](https://raw.githubusercontent.com/DesignedSimplicity/MetaGraffiti/master/Documentation/Admin/Topo-Track-Trail.png)

## [TrackEditService](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/MetaGraffiti.Base/Services/TrackEditService.cs)

Loads the track and point data in a single GPX file. Contains methods to manipulate the data as required by the track editor user experience with the ultimate goal of to provide polished data to be published in the repository. 

![Topo Track Modify](https://raw.githubusercontent.com/DesignedSimplicity/MetaGraffiti/master/Documentation/Admin/Topo-Track-Modify.png)

# [CartoPlaceService](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/MetaGraffiti.Base/Services/CartoPlaceService.cs)

Iterates over the data provided from the TripSheetService in order to match it with existing data in the repository or augment it with data from the Google Maps API. Also provides the functionality required to filter and display geographical place data on maps and in reports. 

![Carto Search](https://raw.githubusercontent.com/DesignedSimplicity/MetaGraffiti/master/Documentation/Admin/Carto-Search.png)

## [TripSheetService](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/MetaGraffiti.Base/Services/TripSheetService.cs)

Provides the core functionality to load a list of places from a spreadsheet which is used to feed the Ortho, Carto and Topo services. 

![Carto Report](https://raw.githubusercontent.com/DesignedSimplicity/MetaGraffiti/master/Documentation/Admin/Carto-Report.png)

### The [Administration Portal](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/Documentation/Admin/README.md) readme file shows additional details regarding the user experience of these services.