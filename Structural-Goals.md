## Provide Node Based GUI and Data Structures

## Timeline Independence
AppCore shall not have a current time or frame. [NodeOwningObjects](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodeowningobject) shall be expected to provide these independently in a way that they do not conflict with each other.

Example Case: An instance of a **TimelineWidget** will maintain a Timeline with several **NodeGraph** Nodes on it. Each **NodeGraph** when opened will have it's own separate timeline, so that when viewed that **nodegraph** may have data ranging from 0 to 100 where on the timeline that same data appears at the node's position at frame 800 to 900 

In this way, different kinds of [WidgetLinkedNodes](https://github.com/ThomasMcVay/MediaApp/wiki/Structural-Concepts#nodelinkedwidget-or-widgetlinkednode) will be infinitely nestable.
## Active Terminal and Script Widget
   Active scripting interface in the terminal built from python [cmd module](https://docs.python.org/3.4/library/cmd.html) similar in style to [pdb](https://docs.python.org/3.4/library/pdb.html)
   Active scripting interface in the gui as a provided widget 
## Simple Knobs
   Simple Knobs need to provide both a simplified data structure and a gui.
   Simple Knobs need to be ownable by other knobs and widgets. 
## Complex Knobs 
   Implement their own keyframes and GUI's

## Easily Accessible Icons


  