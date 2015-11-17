### Table of Contents:

1. [Preamble](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#notes)

2. [Blend Shape](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#blend-shape) 

3. [Cluster Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#cluster-deformer) 

4. [Texture Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#texture-deformer)
 
5. [Wire Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#wire-deformer) 

6. [Wrap/Lattice Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#wrap-deformer-lattice-deformer) 

7. [Muscle Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#muscle-deformer) 

8. [Point on Curve Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#point-on-curve-deformer)

9. [Influence Objects](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#influence-objects) 



***



# Preamble
To make our face change its appearance, we will be using some of the deformers that Maya provides. This document will discuss our investigations and some usage of each of these deformers.

We have produced short video demonstrations of some of the various deformers and posted them on a [Google Drive Shared Location](https://drive.google.com/folderview?id=0B9WchRkSOWwJNFhlcXNJWGJyekE&usp=sharing).

**NOTICE:** There is warning that is common to almost all of these deformers that indicates that animation/rigging should only be performed on a polished/completed mesh.
> Danger:
Avoid changing the number of a deformable object’s points (for example, CVs, vertices, or lattice points) after you create a deformer. Changing the number of points can lead to unexpected deformation effects. Try to be sure you are happy with the deformable object’s topology before you begin using deformers. Save a copy of the object in case you want to do further modeling later on.

This warning unfortunately indicates that modeling efforts should be performed and completed prior to performing animation/rigging and that modeling *cannot* be done concurrently.



# Blend Shape
The concept of a blend shape is to have an interpolation between two identical geometries/meshes that have different shapes. We can apply many blend shapes to one mesh. The result is a collection of "Blend Shape Sliders" that give finite control over a collection of deformers of a geometry.

## Notes
<http://www.lynda.com/Maya-tutorials/Manipulating-faces-blend-shapes/191956/437083-4.html>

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



# Cluster Deformer
Cluster Deformer gives a handle to a set of vertices. Modifying that handle adjusts the vertices and mesh just as if the user had adjusted those vertices manually. The benefit being that the vertices to be deformed can be chosen one time then arbitrarily modified.

## Notes
<https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/Maya/files/GUID-27D81891-8571-4F64-A79F-EF6ABC7D5484-htm.html>

This deformer feels like more of a building block than a really helpful tool. If the goal is a deformation that can be described as "a transform applied to a subset of vertices," then the cluster deformer is the correct tool. For most tasks of any higher complexity, we would be better served by making use of a different deformer.  Note, however, that cluster deformers may be useful for the creation of shapes that may then be easily used as keys for the blend shape deformer.
* It is very easy to create a cluster deformer
* Cluster deformers describe modifications of a collection of vertices
* Cluster deformers have no built-in constraint
  * once a cluster deformer is created it can be transformed in any way



# Texture Deformer
Instead of applying a texture as a material on an object, use a texture to adjust the vertices. This is hard to describe but the effect is that the darker parts of the texture result in depressions, while the lighter parts of the texture result in mounds.

## Notes
<https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/Maya/files/GUID-3B002998-EFC0-4C30-B19C-C96812BF4B92-htm.html>

This could be an interesting method for adjusting a topology based on a 2D PNG applied as a texture deformer. Ultimately though, this doesn't give more than vertices transformation based on a PNG which is much less powerful than manually adjusting the vertices in 3D space. This type of deformer is much more useful when used for terrain, such as making a mountain range with dips/ridges that match the material texture painted onto the mesh.



# Wire Deformer
In wire deformation, we make use of a NURBS curve that encloses and binds some set of the vertices on our face mesh.  When we manipulate the curve, the geometry bound within that curve is altered sympathetically.  The end result is not dissimilar to the output of a cluster deformer, but with the caveat that we may have a somewhat more natural feeling level of control, if we created our NURBS object correctly. 

## Notes
<https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/Maya/files/Wire-deformer-htm.html>

Blend shapes give us the ability to automate something like traditional hand-drawn animation techniques: we've got some key frames, but the work in between isn't very important.  Cluster deformers are a bit more like claymation: we have complete and utter control over the shape of the object, but nothing is handled for us, so we're going to have to do a lot of manual work.  Wire deformers, in this context, are a bit more like attaching strings to some figurines and turning the whole affair into a puppet show.  We might sacrifice a bit of fine-grained control, but for an equivalent amount of effort with a cluster deformer, the wire deformer tends to produce much nicer looking results.

## More Notes
Wire deformer give the ability to modify verticies based on a NURBs curve's transformation and verticies. Deformations made to the NURBs curve are indirectly represented on the object-under-effect. Wire deformers feel like a good candidate for basic control of lines on a face.

A very nice feature of wire deformers is the ability to "paint weights" which essentially let the object know how much each of its vertex should be effected by the wire deformer. 


# Wrap Deformer, Lattice Deformer
The lattice deformer may be thought of almost as a special case of more general wrap deformers.  A lattice deformer produces a polygonal cube surrounding an object, which acts something like a 3D wire deformer projected around the entire object: by manipulating the vertices of the cube surrounding the object of interest, the object is deformed in a like fashion.  Wrap deformers, more generally, allow you to use NURBS polygons in arbitrary positions (both inside and outside of an object) to exert influence over a mesh.  This is helpful for situations in which you want to cause vertices to protrude, not just in a particular direction, but in a particular shape, say, around a cone, or a bisected cylinder.  This particular trick makes use of [Influence Objects](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#influence-objects), which are discussed later.

## Notes
<https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/Maya/files/Wrap-deformer-htm.html>
<http://download.autodesk.com/global/docs/maya2013/en_us/index.html?url=files/Lattice_deformer_What_are_lattice_deformers_.htm,topicNumber=d30e328417>

Lattice deformers look like they'll exert too much control over most of our model (though they might be a low overhead way to alter the eccentricity of the head) to be very useful.  Wrap deformers seem very powerful, but they seem like overkill for our needs.  If we wanted to, say, make the eyes bulge out of the head as one degree of freedom for our face, this might actually be quite helpful, as it seems like you could use a wrap deformer to attach a sphere inside the head to the movement of the region by the eye, causing it to protrude somewhat grotesquely.



# Muscle Deformer
The Muscle Deformer is intended to create a sort of muscle fiber shape and bind its properties to a pair of endpoint such as a "joint," such that a change in flexion of that joint results in the stretching or compression of that muscle's shape, and the displacement of the muscle to correspond to a changed endpoint (due to the flexion of the joint in question).  By combining this with a wrap deformer, we can imagine causing a layer of skin over -- say, a bicep -- to automatically bulge or flatten in a realistic manner as an arm is flexed.  Indeed, there is a whole set of Maya tools dedicated to combining muscle deformers with skin-like surfaces in order to make such an operation easier.  Addendum: a physical joint isn't actually required: similar to real muscles, we could join the muscle fiber to loci on the face surface to create creases or stretches of nearby surfaces.

## Notes
<http://download.autodesk.com/us/maya/2010help/index.html?url=Skin_Deformation_Apply_the_Muscle_deformer.htm,topicNumber=d0e366198>

Muscle deformers are super exciting, and it looks like, if we so desired, we could use them to create an anatomically correct face model, complete with human musculature that causes the face to stretch, wrinkle, bend, and jiggle, much the same way a real face would.  This would, however, be overkill of the highest order: well outside the scope of this class, well beyond the time allotted by this class, and generally more difficult than I'd care to imagine in much detail.  I would prefer to avoid using this one.



# Point-on-curve Deformer
Autodesk periodically names things very accurately: in this case, the point on curve deformer is exactly what it says on the tin.  It's a deformer that allows you to drag part of a NURBS curve around and poke at it, and have the rest of the curve react smoothly to that displacement/rotation/re-sizing.  Addendum: NURBS curves are also used in wire deformers, so we could use a combination of the two if we wanted to introduce some real fancy deformation behavior.  That is, we could bind a NURBS curve to some section of the face, then use a point-on-curve deformer to interact with the curve, propagating the changes down to the section of face enclosed within the curve.  I don't know why we'd do that, but we could.

## Notes
<http://download.autodesk.com/us/maya/2010help/index.html?url=Skin_Deformation_Apply_the_Muscle_deformer.htm,topicNumber=d0e366198>

This seems like a very useful primitive for a number of tasks that are probably not ours.  Maybe if we were using some kind of separate NURBS curve to represent, say, eyebrows?  Then we could use this deformer to wonkify the eyebrows easily.  But, that sounds like a weird way to implement eyebrows in the first place.  Like I said above, we could stack it with wire deformers (or wrap deformers, I think), but I don't see a use case for that at the moment. All in all, I'm not getting a real "this is super useful vibe" from this particular tool at the moment. 



# Influence Objects
I actually talked a bit about influence objects earlier, up in the section on wrap deformers.  Influence, in this sense of the word, is the degree to which a shape may be altered by the influence of some external object.  Much like gravity, it can be visualized as a sort of field emanating from our chosen object, with the caveat that we can use a little paintbrush-y tool to alter the field at any point we like.  Once again, this is handy when we want to make things protrude in specific ways.  The example discussed in the documentation considers making the bend in an elbow look more natural by creating a sphere inside the joint and moving it to deform the bend.

## Notes
<http://download.autodesk.com/us/maya/2009help/index.html?url=Smooth_skinning_Influence_objects.htm,topicNumber=d0e21058>

As was mentioned in the [Wrap Deformer](https://github.com/pemj/MayaPy/wiki/Maya-Deformers:-Facial-Rigging#wrap-deformer-lattice-deformer) section, this seems marginally useful, but perhaps not what we want to focus on at the moment.  It could produce some realistic bulge-y eyeballs, but, we could probably make that happen more easily with a cluster deformer or wire deformer.