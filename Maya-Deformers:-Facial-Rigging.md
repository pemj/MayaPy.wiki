To make our face change its appearance, we will be using some of the deformers that Maya provides. This document will discuss our investigations and some usage of each of these deformers.

# Blend Shape
The concept of a blend shape is to have an interpolation between two identical geometries/meshes that have different shapes. We can apply many blend shapes to one mesh. The result is a collection of "Blend Shape Sliders" that give finite control over a collection of deformers of a geometry.

## Ryan's Notes
This seems like a very easy to use deformer that can accomplish our needs. When looking at facial rigging tutorials that use blend shapes, each component of the face is modified using a different blend shape and the end result is that each deformation can be induced with varying amounts of intensity. Deforming with a blend shape offers very precise control of deformations. There is a good bit of manual effort to perform deformations using this method.
* Cannot use the blend shape with Object Transformations, can only be applied to mesh/vertices modifications

## Usage
Adding a blend shape deformer to a mesh:
* Mesh: the name of our original mesh that we will be deforming; e.g. Face
* DeformedMesh: The name of the deformed mesh that is in the 'end goal' state; e.g. SmilingFace, FrowningFace
* BlendShape: The attribute/node of the original Mesh that deforms the original Mesh into the Deformed Mesh. 

1. Make a duplicate of Mesh, call it DeformedMesh
2. Modify DeformedMesh to the end goal
  * transform the vertices but do NOT modify the mesh's geometry
  * for a basic demonstration, grab a single vertex and move it dramatically from its original location
3. Select DeformedMesh, Shift-select original mesh, **Anim Deform | Blend Shape**
4. Now the the blend shape has been created, to use it simply goto **Windows | Animation Editors | Blend Shapes**
5. There will be a slider with the title "DeformedMesh", adjust that slider to see the blend shape applied to the original mesh.
