### Links and Deformers

Links and Deformers in Mantis are a class of nodes that set up relationships between xForm nodes. The Link nodes are mostly the same as Blender's cosntraints, with nearly-identical layouts, with a few exceptions. If you are familiar with Blender's existing constraints system, you'll feel at home using Link nodes. Deformer nodes are likewise modeled after Blender's deform modifiers, so they should feel familiar, too. Differences from the standard Blender features will be the main focus of this article.

Note on accessing Custom Space:
Custom space can be accessed by plugging in an xForm node into the Owner and Target space sockets. It is recommended to plug it into the Target Space primarily. 

### Link (Transform) Nodes

#### Copy Location

#### Copy Rotation

#### Copy Scale

#### Copy Transform

#### Limit Location

#### Limit Rotation

#### Limit Scale

#### Limit Distance

#### Transformation

#### Floor

### Link (Tracking) Nodes

### Link (Inheritance) Nodes

#### Inherit
The Inherit node represents the relation between two xForm nodes.

Inherit nodes have the following inputs:
- **Inherit Rotation**
    -  Bone/Object inherits rotation or scale from parent bone.
- **Inherit Scale**
    -  Specifies how the bone inherits scaling from the parent bone.
    -  Enum: Full, Average, Aligned, Fix, Shear, None
- **Connected**
    -  When bone has a parent, bone's head is stuck to the parent's tail.
- **Parent**
    -  The parent xForm, either a bone in the same armature or an object

#### Inherit (constraint)
Represents a Child Of constraint.

#### Armature (constraint)
Represents an Armature constraint (not an armature object or modifier).

### Deformer Nodes

#### Armature Deform
Represents an Armature modifier (not an armature object or constraint) which deforms an object's mesh using an armature object.

Armature Deform nodes have the following inputs:
- **Armature Object**
- **Blend Vertex Group**
- **Invert Vertex Group**
- **Preserve Volume**
- **Use Multi Modifier**
- **Use Envelopes**
- **Use Vertex Groups**
- **Deformer**
    -  Deformer nodes plugged in here will be before this one in the generated modifier stack.
- **Skinning Method**
    -  Enum:
        -   Use Existing Groups
        -   Automatic (Heat)
            -    Blender's automatic weighting.
        -   Copy from object
            -    Uses a data transfer modifier to copy all vertex groups from another object with nearest face interpolated mapping.

#### Hook Deform

#### Morph Deform

#### Surface Deform

#### Mesh Deform

#### Lattice Deform

#### Smooth Deform

