# Entity fields
* Tag (String) _Random 16 character string to identify from other similar entities_
* Name (String) _Set/Get a name for the entity_
* isActive (Boolean) _Whether the entity should be rendered and updated or not_

## Creating an Entity

Coming soon

## EntityComponents

* TransformComponent
* PhysicsComponent

_Some components require another component. (Ex. PhysicsComponent relies on TransformComponent to move its position based on the velocity)_

# Adding a component

## Create a component

`TransformComponent component = new TransformComponent(game);`

## Assign component to entity

`entityObject.addComponent(component);`