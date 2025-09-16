# Creating your first Mantis tree
With Mantis you can generate Blender-native rigs via a Mantis Node Graph.

<img width="229" height="50" alt="image" src="https://github.com/user-attachments/assets/97569b3f-828d-4b85-8c2b-cf4ca8dc4f63" />

Open a Rigging Nodes editor area, this is where you can create and generate rigs

(⚠️ rigs cannot be generated in the Rigging Nodes Schema area ⚠️)


Like in the Material or Geometry Node editors, the Node menu of this editor is where you can create new nodes from. Create an Armature node (Node menu > Add > Transform > Armature). Mantis will automatically run when you change the Mantis Tree, placing the Armature node will create an armature of matching name in the active scene collection (Mantis will always output into the active scene collection). If you wish to regenerate the Mantis Tree manually or even turn off Live Updates, which may be demanding for large trees, you can navigate to sidetab > Mantis tab > Active Tree panel.


Next create an Inherit node (Node menu > Add > Link (Inheritance) > Inherit) and connect the Parent socket to the Armature node's xForm Out socket. xForm sockets represent objects, armature objects, and bones; xForms hold the matrix, name, and if it's an object also it's geometry (which in Mantis includes meshes, curves, and objects without geometry are empties).


Create an Bone node (Node menu > Add > Transform > Bone). ⚠️ You must give the Bone node a name for the bone ⚠️. The Bone node's Matrix socket doesn't have a connection so the tree at this point will create a bone located at 0,0,0 pointed 1 meter in the Y axis with it's roll aligned to point the bone's Z axis to the world's Z axis.


Create a Meta-Rig node (Node menu > Add > Matrix > Meta-Rig), it's at the top of the list but do explore the rest later. Assign an existing armature to be your metarig and select a bone from it, connect the Matrix socket to the Bone node's Matrix socket and then you should have this:
<img width="727" height="513" alt="image" src="https://github.com/user-attachments/assets/997443b7-d738-4526-933d-5ccc07177a64" />

⚠️ If you should ever find your graph isn't generating with up-to-date matrices or isn't beehaving as expected, try manually clearing the cache (Mantis sidebar tab > Active Tree > Clear Node Tree Cache) ⚠️