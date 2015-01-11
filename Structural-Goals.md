## Provide Node Based GUI and Data Structures
The entire foundation of the MediaApp data structure is based around Nodes that contain Knobs. If your user has some data, it should be inside of a Node. Nodes can not be transfered between NodeOwningObjects. Paste functionality is provided by creating an entirely new node, see Copy/Paste below

This enables us to use generic project saving/loading, and generic undo redo functions that cost so much to develop on a per application basis.

## Generic saving and loading.
A single generic format for saving Project files will suffice. 
The files will be constructed as human editable ascii files with heavy reliance on [pprint.pformat](https://docs.python.org/3.4/library/pprint.html) in three layers:
  * AppCore.AppAttributes
  * AppCore.Nodes
  * AppCore.UndoQueue

At load time Instances of Nodes will be reconstructed with heavy reliance on `eval` Security concerns associated with these types of executions will be addressed directly in the load project functions.

## UndoQueue
Knobs are the only modifiable objects in MediaApp that can either be undone or redone. 
**There are 2 exceptions to this rule:**
 * Node creation and deletion. (Because they contain Knobs)
 * Widgets that implement their own QUndoStack such as QTextEdit (Used in the ScriptEditor Widget) Undo operations in a QUndoStack will not be registered with any MediaApp UndoQueue, and are simply left to be useful in their own contexts.


UndoQueue items are either single tuples, or lists of tuples, a given UndoQueue may contain a mixture of both.

**Contents of each tuple:**
0. A the memory address at which the corresponding object exists. If it is a Node/Knob that has been created or deleted, this is simply a value of True or False accordingly. 
1. A [pkl](https://docs.python.org/3.4/library/pickle.html) of the object that can used to simply replace the Knob/Node in question at the time an undo/redo action is called.

**There are 4 levels of UndoQueues:**
 1. AppCore.UndoQueue provides a global undo context, in which all undo/redo objects are ultimately registered. Can be accessed via edit menu, or an assigned keyboard shortcut. Order of objects is subject to change
 2. NodeOwningObject.UndoQueue Lists of changes to multiple knobs at a time are registered (ie xpos, ypos). Additionally Creation or Deletion of Nodes will be registered by the NodeOwningObject. The primary case for this is drag events, in which a special watch flag is set with AppCore.UndoQueue to watch for and return changes for a given period of time.
 3. Node.UndoQueue Changes to any Knob are registered. Additionally Creation or Deletion of Knobs will be registered by the Node. 
 4. Knob.UndoQueue is the lowest level of UndoQueue, objects are registered with both the parent Node, and with AppCore. In the event parent is not a node, or there is no parent, objects are not registered at all. Can be accessed via assigned keyboard shortcuts when the Knob has focus. Undo Objects are added exclusively by setValue or setScript. setValue and setScript both accept the kwarg `undo = False` for instances where one of these functions is called repeatedly, and multiple undo events are not desirable (ie a drag event).

Special Cases:
 * Node or Knob Creation or deletion. Changes to order AppCore.UndoQueue does not affect or be affected by creation or deletion of objects because once they are deleted, their contextual UndoQueues exist only as serialized objects in AppCore.UndoQueue, and will not be available to the user to make any calls that would modify the order.
 * RunOnce Scripts that are designed to be undoable. ScriptButtons are a special class of Knob that implement an UndoQueue very similar to that of NodeOwningObject, before the script starts, the knob calls AppCore.captureUndoSequence(), AppCore sets a flag and starts adding Undo objects to a list as they come in. Where the ScriptButton diverges from a NodeOwningObject though is that it then calls AppCore.popUndoSequence() instead of AppCore.retreiveUndoSequence(). This is because it is not practical for a script button to accept a setFocus event by the user, the only obvious place to run the undo event is in the global context.
 * Looping Scripts that are designed not to be undoable, 
## Contextual Undo
Contextual undo events are handled by individual subclasses of the [UndoQueueingObject](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#undoqueueingobject) each registers events, with both its own UndoQueue/RedoQueue, and its parent object's UndoQueue. If no parent is found, the parent has no UndoQueue, or the parent specifically disallows registration of Undo Objects from its children, 

When a contextual undo event occurs, the undo event is moved from AppCore.UndoQueue to the top of AppCore.RedoQueue, and also from the object's UndoQueue to the object's RedoQueue, and moved to the top of the RedoQueue at both levels.

## Timeline Independence
AppCore does not have a current time or frame. [NodeOwningObjects](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject) shall be expected to provide these independently in a way that they do not conflict with each other.

Example Case: An instance of a **TimelineWidget** will maintain a Timeline with several **NodeGraph** Nodes on it. Each **NodeGraph** when opened will have it's own separate timeline, so that when viewed that **nodegraph** may have data ranging from 0 to 100 where on the timeline that same data appears at the node's position at frame 800 to 900 

In this way, different kinds of [WidgetLinkedNodes](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodelinkedwidget-or-widgetlinkednode) will be infinitely nestable.

## Active Terminal and Script Widget
   Active scripting interface in the terminal built from python [cmd module](https://docs.python.org/3.4/library/cmd.html) similar in style to [pdb](https://docs.python.org/3.4/library/pdb.html)
   Active scripting interface in the gui as a provided widget

## Generic widgets that will handle necessary data from any conceivable media type:
   * ViewerWidget (Arguably the most complex cross media task, best achieved with a variety of subclasses)
   * GraphWidget (Does not handle data, It's up to the nodes to define accepted data types)
   * NodeGraph (Just a subclass of GraphWidget)
   * TimelineWidget (Just a subclass of GraphWidget)
   * CurveEditorWidget (Really only ever takes data from Knobs)
   * PropertiesBin (Just an abstraction for displaying [QDockWidgets](https://pyside.github.io/docs/pyside/PySide/QtGui/QDockWidget.html) that contain Knobs
   * BrowserBin (File browser supporting a variety of modes, collapsing file sequences, etc)
   * ScriptEditor 

## Node types spanning a variety of media types
Media types will include but are not limited to:
   * Image Data/Streams
   * 2D and 3D Vector Data
   * Array Data/Streams
   * Audio Data/Streams
   * Packet Streams

## Math
Mathematic formulas used in the construction of nodes for various media types, so that standard effects can be achieved. 

Example A Gamma formula for image data might be used in a color correction node, or a phase formula for audio data might be used to provide a phase modulation effect.
   
## Simple Knobs
   Simple Knobs need to provide both a simplified data structure and a gui.
   Simple Knobs need to be ownable by other knobs and widgets. 
## Complex Knobs 
   Implement their own key frames and GUI's

## Easily Accessible Icons
   svg files are loaded automatically by IconFromSVG, and exposed as functions in the Icons package. The use of functions rather than instances here is important, because the icons get converted to a QIcon the contains a memory heavy QPixmap. By using a function, the QIcon isn't created in memory until you call for it, in this way I can add thousands of icons taking minimal disk space without impacting available memory. 


  