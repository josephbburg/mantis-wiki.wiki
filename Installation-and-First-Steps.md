## Installation and First Steps

Mantis only supports **Blender 4.2** and **Blender 4.3** at this time.

Mantis is a Blender Extension. Install the extension from within Blender:
1. Open Blender and go to Edit>Preferences from the menu in the topbar.
2. Navigate to the Get Extensions Tab.
3. Add a new Extension Repository by clicking on "Repositories" in the top right and clicking the "+" symbol that appears in the drop-down panel. Choose "Add Remote Repository".
4. For the URL, enter: "https://nodes.tools/extensions"
5. Now, use the search-bar at the top to search for Mantis
6. When you see Mantis appear in the list at the top, click "Install".

Make sure to update Mantis, either by enabling automatic updates from the extension Repository settings (see step 3), or by re-installing it from the extension.


If for some reason you do not want to use the extension, Mantis is available as a direct download from [nodes.tools](https://nodes.tools).

### First Steps

The first thing you need to do after installing the extension is to create a graph. Make a new panel by clicking and dragging from the corner of an existing panel. In the Panel Type dropdown, select Rigging Nodes (or press Shift-F3 until the node-graph is a Rigging Nodes graph).

<img width="229" height="50" alt="image" src="https://github.com/user-attachments/assets/97569b3f-828d-4b85-8c2b-cf4ca8dc4f63" />


The first object in any Mantis Tree is an armature node. Create one by pressing Shift-A and choosing "Transform>Armature". Set the name of the generated armature object by entering a name in the box labeled "Name". You will notice the armature object appear in the outliner, although it will be an empty object without any bones.
**IMPORTANT**: If use the same name as an existing object, that object will be overwritten. Don't reuse names unless you want to update an existing rig. Mantis makes it easy to create many versions of your rigs, so when-in-doubt, make another version and keep going.

Mantis is a _directed_ graph - every connection between nodes reads from left to right, and the tree grows from a root node, or a few root nodes, into a large tree that branches many times. Node graphs typically get bigger from left to right. This is in contrast to other Blender node systems, which tend to have many inputs that feed into a single output. Mantis trees typically have a single root, and the tree doesn't have any explicit "output" because the tree describes the rig itself.

Mantis is a mostly _acyclic_ graph. Do not connect nodes to nodes that come before them, or Mantis will fail. In some circumstances, there may even be bugs that cause Blender to hang for a long time or freeze. I am working hard to solve these problems - but the best way to avoid them is to follow the rules!
Currently, there are only a few backwards-connections that are supported:
- **Driver** Node-Links (colored purple)
- **Custom Object xForm Override** (only available on Bones that already have a Custom Object plugged in).

Do not plug a node into a node that comes before it under any other circumstances. It won't work and you may get confusing error messages.

Next, you'll need to learn about different kinds of nodes.