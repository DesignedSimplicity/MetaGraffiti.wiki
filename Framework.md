## MetaGraffiti is separated into three main components

* `MetaGraffiti.Base` Contains the core framework
* `MetaGraffiti.Base.Tests` Test coverage for the core framework
* `MetaGraffiti.Web.Admin` User interface for the management portal

Additional projects and namespaces are a work-in-progress and follow an intrinsic naming convention.

## MetaGraffiti.Base hosts three root namespaces

* `Common` Type/string helpers, interfaces and extensions used across all projects
* `Modules` Complex interdependent business logic classes further segmented into discrete functional groups
* `Services` Aggregates and exposes internal Modules and external dependencies into discrete consumable functional components

