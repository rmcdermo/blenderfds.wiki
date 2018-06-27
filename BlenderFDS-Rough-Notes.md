These are notes on getting started with BlenderFDS.

### Deleting a SURF

In Blender a SURF is a Blender Material.  To remove a material from the dropdown list, first remove it from all objects.  It will then have a 0 next to it (the number tells you how many objects us it, F is for stored materials).  Save the `.blend` file and re-open it.  The material will be gone.

[Ref](https://blenderartists.org/t/how-do-i-delete-materials/356966)

### Setting material type of specific mesh faces

[Ref](https://blender.stackexchange.com/questions/516/add-different-materials-to-different-parts-of-a-mesh)

### Preserving face materials when merging objects

When doing a boolean union between two objects make sure both objects have the same list of available materials so that faces of the new mesh have the origin materials retained.

[Ref](https://blender.stackexchange.com/questions/18337/how-can-i-preserve-both-materials-from-two-meshes-that-undergo-boolean-union)