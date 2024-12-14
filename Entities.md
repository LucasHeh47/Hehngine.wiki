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