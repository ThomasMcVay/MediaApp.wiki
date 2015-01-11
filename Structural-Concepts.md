### Near User End Framework Model (NUE Framework)
  In order to better explain the purpose and scope of the MediaApp framework, I am 
  inventing a term "Near User End Framework" to describe a model of programming
  I haven't seen anywhere before. For brevity I will shorten it to "**NUE Framework**"

  There is likely a better term already in use by other developers to describe what I am 
  doing, but I don't have the experience to say for sure. This invention should suffice for now, and I will replace this term
  in the documentation once I find a suitable substitute.

The model in its simplest form can be broken into 3 layers, with 2 additional layers are possible depending on the [Structural Goals](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Goals) of the **NUE Framework**:
  1. **Underlying Framework** - Pyside(QT)
  2. **Near User End Framework** - MediaApp
  3. **User End Application** - Your Application
  4. **User End Scripts** - Scripts developed for the User End Applications's API
  5. **User End Projects** - Projects developed using your Application

In short, the idea behind the NUE Framework is to provide a developer with as
many structures as are made obvious by considering both the **Underlying Framework**
and a given set of [Structural Goals](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Goals)

The primary difference between a **NUE Framework** and a regular Framework is that an **NUE Framework** has 
structural requirements that make it unsuitable for other Frameworks to be developed from it. Also because the 
explicit intent of the **NUE Framework** is to not be more than one step away from a **User End Application**, 
certain amounts of language abuse and magic are made less cumbersome. Of course this not extend the developer unlimited license to make their code none generic, but it does limit the range of supported use
cases substantially enough to make these types of abuses easier to justify.


In the case of MediaApp, the primary structural goal is to provide Node Based GUIs and data structures. The 
complexity inherent in such a structure necessitates the use of the **NUE Framework**. An example of the abuses I mentioned can be found in the [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore) section below, where I am abusing the sys.modules dictionary for the purposes of simplifying the namespace of the api.

## AppCore
  **AppCore** is an instance of the AppCore.Core class registered in `sys.modules` as 'AppCore'. See [here](http://code.activestate.com/recipes/65207-constants-in-python/) for the genesis of this idea. By using this obscure pattern I am able to expose the instance as if it were a module, and greatly simplify the namespace

    import AppCore
    print AppCore.allNodes()

  **AppCore** is not explicitly defined as a [singleton](https://kasunh.wordpress.com/2012/10/08/singleton-in-python/), but since it creates a `QtGui.QApplication` object as part of its `__init__()` method, [PySide](https://pyside.github.io/docs/pyside/index.html) will raise an error if you attempt to call another instance of it.

  **AppCore** is a special subclass of [NodeOwningObject](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject), containing its own nodes for the purpose of providing a root structure to the application.

  **AppCore** also provides 3 different dictionaries of settings for the Various levels of 
## NodeOwningObject
  A **NodeOwningObject** is an object that implements a number of methods for
  creating and managing nodes. **NodeOwningObjects** will usually do this by 
  inheriting the **NodeOwningObject** class.

  By default all of the nodes that a **NodeOwningObject** creates or registers
  are subsequently registered with [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore) . This can be overridden, but is
  highly discouraged as this will break default project saving/loading 
  functionality, and any other methods that depend on the `AppCore.allNodes()`
  method.

  [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore) is a special subclass of **NodeOwningObject** that has overridden most of 
  the classes default methods.

## NodeLinkedWidget or WidgetLinkedNode
A **NodeLinkedWidget** is a widget, that upon creation, will create a specialized node for itself with the [NodeOwningObject](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject) it is assigned to. If no [NodeOwningObject](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject) is assigned, it will create the node with

Alternatively, a **WidgetLinkedNode** is a node that will, upon creation, create an instance of the widget type that it is linked to, and call `AppCore.dockThisWidget(widget)`
## ActiveNode
  [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore)  allows for exactly one node to be active at any given time. I currently can not think of a need for the use of an active Node for each [NodeOwningObject](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject).

  Editing of a node is not precluded by its lack of active status. The status assignment is simply so that nodes and widgets may be sensitive to a node's active status.

  If the node is providing anything to a particular class of objects, the **ActiveNode** is expected to know what attributes the object will attempt to call for, and implement them accordingly.

## SensitiveObjects
  Objects may be registered with [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore) as sensitive to the [ActiveNode](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#activenode). **SensitiveObjects** are expected to implement `setActiveNode` as a method to receive pointers to the active node. This is necessary because the [ActiveNode](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#activenode) will often provide QT Objects such as a [QToolBar](https://pyside.github.io/docs/pyside/PySide/QtGui/QToolBar.html), and QT's design makes it impractical to call `AppCore.getActiveObject()` each time these objects are painted on screen. 

  When `AppCore.setActiveNode` is called, `setActiveNode` will be called on each registered with [AppCore](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#appcore). The object provided may be None.
    
  When attempting to call or retrieve attributes from the [ActiveNode](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#activenode), the **SensitiveObject** is expected to call `hasattr()` and `callable()` accordingly on the [ActiveNode](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#activenode) and attribute so that an exception does not occur. The [ActiveNode](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#activenode) may or may not have implemented the attribute the **SensitiveObject** is asking for.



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

## UndoQueueingKnob
  An **UndoQueueingKnob** provides undo/redo queue functions at a level individual to an a knob.
  Undo actions will be created in the same way they are at the AppCore level using the [pkl](https://docs.python.org/3.4/library/pickle.html) module. Once created inside the object they are then additionally registered to AppCore. 


## UndoQueue
Knobs are the only modifiable objects in MediaApp that can either be undone or redone. 
**There are 2 exceptions to this rule:**
 * Node creation and deletion. (Because they contain Knobs)
 * Widgets that implement their own QUndoStack such as QTextEdit (Used in the ScriptEditor Widget) Undo operations in a QUndoStack will not be registered with any MediaApp UndoQueue, and are simply left to be useful in their own contexts.


UndoQueue items are either single tuples, or lists of tuples, a given UndoQueue may contain a mixture of both.

**Contents of each tuple:**
  0. A the memory address at which the corresponding object exists. If it is a Node/Knob that has been created or deleted, this is simply a value of True or False accordingly.
  1. An **UndoAction** which is sa /tring that contains a executable call that will either:
    
    * set value or script of a Knob back to where it was. (example "AppCore.TimeLineWidget['Clip001']['xpos'].setValue(50)").
    * Delete a Node or Knob that was created (Can't be by nodeName, has to be by pointer, investigate pkl pointer recration effect)
    * Recreate a Node or Knob from a [pkl](https://docs.python.org/3.4/library/pickle.html).


**There are 4 levels of UndoQueues:**
 1. AppCore.UndoQueue provides a global undo context, in which all undo/redo objects are ultimately registered. Can be accessed via edit menu, or an assigned keyboard shortcut. Order of objects is subject to change
 2. NodeOwningObject.UndoQueue Lists of changes to multiple knobs at a time are registered (ie xpos, ypos). Additionally Creation or Deletion of Nodes will be registered by the NodeOwningObject. The primary case for this is drag events, in which a special watch flag is set with AppCore.UndoQueue to watch for and return changes for a given period of time. Undo/Redo events are broadcast to AppCore so that the object may be flipped.

 3. Node.UndoQueue Changes to any Knob are registered. Additionally Creation or Deletion of Knobs will be registered by the Node. Undo/Redo events are broadcast to Parents/AppCore, so the object may be flipped.
 4. Knob.UndoQueue is the lowest level of UndoQueue, objects are registered with both the parent Node, and with AppCore. In the event parent is not a node, or there is no parent, objects are not registered at all. Undo Objects are added exclusively by setValue or setScript. setValue and setScript both accept the kwarg `undo = False` for instances where one of these functions is called repeatedly, and multiple undo events are not desirable (ie a drag event). Can be accessed via assigned keyboard shortcuts when the Knob has focus. 


Each time an undo/redo event occurs, `processUndoAction(action)` or `processRedoAction(action)` is called on the Knob, passing the set parameter to it. In both cases the first thing the Knob does is call `flipUndoAction(action)`, or `flipRedoAction(action)` on all of its ancestors. No matter where the action is at in any queue, unless it is part of an **ActionSequence**, it is flipped from undo/redo to the top of the opposite stack. If the action is part of an **ActionSequence** it is left alone.

(TODO: what about memory addressing?)



Special Cases:
 * Node or Knob Creation or deletion. Changes to order AppCore.UndoQueue does not affect or be affected by creation or deletion of objects because once they are deleted, their contextual UndoQueues exist only as serialized objects in AppCore.UndoQueue, and will not be available to the user to make any calls that would modify the order.
 * RunOnce Scripts that are designed to be undoable. ScriptButtons are a special class of Knob that implement an UndoQueue very similar to that of NodeOwningObject, before the script starts, the knob calls AppCore.captureUndoSequence(), AppCore sets a flag and starts adding Undo objects to a list as they come in. Where the ScriptButton diverges from a NodeOwningObject though is that it then calls AppCore.popUndoSequence() instead of AppCore.retreiveUndoSequence(). This is because it is not practical for a script button to accept a setFocus event by the user, the only obvious place to run the undo event is in the global context.
 * Looping Scripts that are designed not to be undoable should call AppCore.ignoreUndoEvents() at the beginning of the script, then call AppCore.registerUndoEvents() at the end.  (A special wrapper for these kinds of scripts that does this automatically may be announced in the future.)