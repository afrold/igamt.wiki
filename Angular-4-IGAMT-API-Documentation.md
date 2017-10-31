# Route Data Access Strategy

Components that depends on an entity data (e.g IgDocumentEdit => IgDocument, SegmentEdit => Segment) must get the ID of the required entity in the ui route as _component_route/:id_

To ensure that the data is loaded before the component is initialized we use **Guards** in the route as : 

    path : ':id',
    canActivate : [ GUARD ],
    component : COMPONENT,
    children : [ ... ]

## Guard

The Guard's main role is to check the consistency of the ID passed and getting the data referenced by the latter : 

- Preconditions : 
* The ID must exist
* The ID must be coherent with the rest of the route's loaded data (e.g does the loaded segment belong the the IG loaded from the route

If the preconditions are satisfied the entity is stored in a way where it can be accessed by any component that need access to the data. (Using the **WorkspaceService**)

## Workspace Service

The workspace service's role is to store the application's state, the only state we store in any given time is minimal and can be extracted from the ui route.

The application's state is nothing more than the selected Entity elements (IG, Segment, Datatype ...)

The Workspace Service is a singleton loaded by the AppModule's provider and should not be provided in a submodule.

### Usage

* You can persist an Entity by using the method : 

`setCurrent(entity : Entity, object : any)`

"**entity**" is an enum that identifies the entities that can be persisted, you can add new keys to the Entity enum if you need to store an entity other than the defined ones. This should be avoided in the case of transient data that serve the purpose of executing a task. Only the entities that are needed to define the application's state at a given route should be persisted by the service.

"**object**" represents the entity's data to persist

* You can get a persisted entity by using the method : 

`getCurrent(entity : Entity)`

Note that an entity will be available to the component linked to it's route and any component down in the hierarchy. There is no guaranty that the data will be available to parent components and it serves no practical purpose.

# View Components
## Badge Display

As part of the visual identity of the tool, each entity has a distinct badge design that will give quick visual identification to the user (IG, Segment, Field, Component ... etc)

In order to maintain the unification of these badges throughout the tool, the **"badge-display"** component should be used, making it easy to maintain and update the badge style in the view.

### Input
- **type : string** : the type of the entity you want to get a badge for, generally accessible under _entity_obj.type_

**NOTE** : This component is not complete further badges should be defined here

## Entity Header

For each selected entity a header is displayed in the right panel to display the information related to that entity (type, name, date last updated, version ...) this view should also be unified throughout the tool for each selectable entity. The **"entity-header"** should be used in the right view element to create the entity's header.

### Input
- **elm : any** : the element that we want to create a header for (object)

**NOTE** : This component is not complete further headers should be defined here

## Guide for creating general components and using them modules

The general components are designed to be used in any part of the tool that requires then and are building blocks for the view. (e.g DisplayBadge, EntityHeader)

### Utils Module

The UtilsModule is the one that declares the view bits that can be reused, these components can be created under the `/common` directory and added to the `/utils/utils.module.ts` file.
You can import this module in any module that uses these components.


