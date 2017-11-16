# RandomchaosMGBase.Transform

***

This class holds all the data required to create a world transform (matrix) used to define an objects position, scale and rotation in world space.

The idea for this came from my use of Unity3D, I dare say, other engines utilize a similar mechanic when dealing with object to world transforms. The idea with this is that it makes it easy to set object as parent transforms for a given object, that is to say, using this mechanic it is easy to stick mesh's (models) together  linked via a hierarchy of transforms. 

For example, you may want to attach a light to the end of a shot gun, simply set the lights parent transform to that of the shotgun and give it a local position to situate it at the end of the weapon.

## Public Properties
Properties that have been denoted as public scope.
### Vector3 Scale
### Vector3 LocalScale
### Vector3 Position
### Vector3 LocaPosition
### Quaternion Rotation
### Quaternion LocalRotation
### Matrix World
### IHasTransform Parent

## Public Methods
### Transform()
### Update()

## Public Static Properties
### Identity