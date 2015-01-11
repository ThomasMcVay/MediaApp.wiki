## Provide Node Based GUI and Data Structures

## Timeline Independence
AppCore shall not have a current time or frame. [NodeOwningObjects](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject) shall be expected to provide these independently in a way that they do not conflict with each other.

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
   * ScriptEditor (Active Script )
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

  