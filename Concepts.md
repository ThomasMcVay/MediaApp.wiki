MediaApp is a "Near user end framework" specifically designed to enable rapid development of node based media applications.

Scope:

Generic Packages:
    Root:
        AppAttributes.py
        AppSettings.py
        AppPrefs.py

    AppCore:
        Generic framework provided by app core
    Windows:
        Dock based QMainWindow with general file and edit functions. 
        Preferences Window that allows for the editing of AppPrefs.py with a simple gui.

Use Specific Packages:
    Widgets:
    Nodes:
    Knobs:
    Icons:
        svg files are loaded automatically by IconFromSVG, and exposed as functions in the Icons package.
        The use of functions rather than instances here is important, because the icons get converted to 
        a QIcon the contains a memory heavy QPixmap. By using a function, the QIcon isn't created in memory
        until you call for it, in this way I can add thousands of icons taking minimal disk space without
        impacting available memory. 
    DataStructures:
    

Structural Concepts:
    
    AppCore:
        AppCore is an instance of the AppCore.Core class registered in sys.modules
        as 'AppCore'. See 
        [here](http://code.activestate.com/recipes/65207-constants-in-python/)[/here]

        AppCore is not explicitly defined as a singleton, but since it creates a
        QApplication object as part of its __init__() method, QT will raise an
        error if you attempt to call another instance of it.
    NodeOwningObject:
        A NodeOwningObject is an object that implements a number of methods for
        creating and managing nodes. NodeOwningObjects will usually do this by 
        inheriting the NodeOwningObject class.

        By default all of the nodes that a NodeOwningObject creates or registers
        are subsequently registered with AppCore. This can be overridden, but is
        highly discouraged as this will break default project saving/loading 
        functionality, and any other methods that depend on the AppCore.allNodes()
        method.

        AppCore is a special type of NodeOwningObject that has overridden most of 
        the classes default methods.
    NodeLinkedWidget:
        A NodeLinkedWidget is a widget, that upon creation, will create a specialized
        node for itself with the NodeOwningObject it is assigned to. If no 
        NodeOwningObject is assigned, it will create the node with
    ActiveNode:
        AppCore allows for exactly one node to be active at any given time. I 
        currently can not think of a need for the use of an active Node for each 
        NodeOwningObject.

        Editing of a node is not precluded by its lack of active status. The status 
        assignment is simply so that nodes and widgets may be sensitive to a node's 
        active status.

        If the node is providing anything to a particular class of objects, the 
        ActiveNode is expected to know what attributes the object will attempt to
        call for, and implement them accordingly.
    SensitiveObjects:
        Objects may be registered with AppCore as sensitive to the ActiveNode. 
        SensitiveObjects are expected to implement setActiveNode as a method to 
        receive pointers to the active node. This is necessary because the 
        ActiveNode will often provide QT Objects such as a QToolBar, and QT's design
        makes it impractical to call AppCore.getActiveObject() each time these 
        objects are painted on screen. 

        When AppCore.setActiveNode is called, setActiveNode will be called on each 
        registered with AppCore. The object provided may be None.
    
        When attempting to call or retrieve attributes from the ActiveNode, the 
        SensitiveObject is expected to call hasattr() and callable() accordingly 
        on the ActiveNode and attribute so that an exception does not occur. The
        ActiveNode may or may not have implemented the attribute the 
        SensitiveObject is asking for.
    TimelineIndependence

