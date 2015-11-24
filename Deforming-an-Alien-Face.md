# Overview
This page is for investigations and the resultant findings when trying to deform an Alien face toward the goal of achieving six different degrees of freedom of a Chernoff Face:

1. Head Eccentricity
    * Height to Width ratio
1. Eye Size
1. Eye Spacing
1. Eyebrow Slope
    * Angry, Surprised
1. Mouth Curvature
1. Mouth Size

# Deforming via Manually Modeled Blend Shapes
We have found most power comes from manually modifying the original mesh via blend shapes.

# Issues

## Translating & Scaling Eyes to Match Eye Sockets
Our current solution for this problem is to simply constrain how we interact with the eyeballs. If we limit their translation and scaling to match the eye socket translation and scaling, then we can easily adjust the eyeballs to match the eye sockets. We do this using a cluster deformer and imposing the constraints on that object instead of directly applying the constraints to the eyeballs. 

## Modifying Head Eccentricity **Without** Effecting Eye Socket
This problem was relatively easily solved by manually assuring that the eye sockets were identical before and after applying the blend shape.

## Mapping Blend Shapes++ to QT Sliders
Solutions:

1. There are cases where it will make sens to have a QT Slider mapped directly to a blend shape, such as:
    * Head Eccentricity
    * Eye size
    * Eye spacing
2. In some cases, it will make sense to have QT Slider be broken down into two different blend shapes. E.g. QT[-1,0) => BlendShape1[0,1] and QT[0,1] => BlendShape2[0,1].  Current applicable cases include:
    * Mouth Shape
    * Eyebrow Angle
3. In other cases, our QT Slider will have to map to blend shapes as well as other deformers.
    * Eye Size
    * Eye Width

# Going Forward
We haven't quite finalized our deformers, but we have prototyped a sufficiently broad subset of the deformer functionality to be well-assured of our ability to carry out the final stage of deformation development with the knowledge and tools at hand.  The python and QT code are about complete, with the exception of namespace issues pending the finalization of the deformers and maya object namespace, and some tweaks regarding the proper blend of parameters for the compound deformer cases listed above.