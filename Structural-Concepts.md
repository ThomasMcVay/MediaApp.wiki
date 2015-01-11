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

## UndoQueueingObject
  An undo owning object provides undo/redo queue functions at a level individual to an object.
  Undo actions will be created in the same way they are at the AppCore level using the [pkl](https://docs.python.org/3.4/library/pickle.html) module. Once created inside the object they are then additionally registered to AppCore. When a contextual undo event occurs, the undo event will be pulled from the AppCore Undo Queue, as well as the Object Undo Queue, and moved to the top of the RedoQueue at both levels.

  In this way contextual undo actions will reorder the AppCore undo queue, so that backtracking through the entire AppCore undo queue will not result in that queue item being processed a second time.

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