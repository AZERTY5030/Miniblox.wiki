`MINIBLOX GAME VERSION = MINIBLOXGAME9.2`

Miniblox initializes the graphics for you once you initialize the window.

Currently, there is a class called "RenderObject" tied to a "PhysicObject". the RenderObject houses the actual rendering code, and the PhysicObject houses physics related code. 

NOTE! PhysicObject is not completed nor is RenderObject.

Creating a RenderObject:
MINIBLOXGAME houses a variable named: renderObjects, renderObjects holds classes with the objects RenderObject.
on every frame, it draws the RenderObjects. RenderObject must be initialized with Vertices. that must be initialized with a Vector4 value and a Color4 value.

next, to put the RenderObject into RenderObjects, you must call it like this:

`renderObjects.Add(new RenderObject(vertices));`

----------------------------------------------------

A new feature in MINIBLOXGAME10 is now the ObjectFactory.

you can call CreateSolidCube so far, it will be expanded soon.