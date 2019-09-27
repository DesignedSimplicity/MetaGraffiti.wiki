The [Administration Portal](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/Documentation/Admin/README.md) creates a number of user experiences which require an orchestrated interaction of both internal and external services to create a fully populated entity for persistence in the repository.

### External

The *Google Maps API* is leveraged to source much of the required geographical metadata. These are wrapped by a set of services and models so they conform to the naming conventions and patterns of the MetaGraffiti Framework. Other 3rd party dependencies can be added within [this service namespace](https://github.com/DesignedSimplicity/MetaGraffiti/tree/master/MetaGraffiti.Base/Services/External) as necessary.

## TripSheetService

This simple service provides the core functionality to load a list of places from a spreadsheet which is used to feed the Ortho module. [TripSheetService.cs](https://github.com/DesignedSimplicity/MetaGraffiti/blob/master/MetaGraffiti.Base/Services/TripSheetService.cs)