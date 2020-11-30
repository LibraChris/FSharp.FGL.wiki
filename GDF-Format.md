# GDF Format

GDF is the file formate used by [The Graph Exploration System (GUESS)](http://graphexploration.cond.org/) . It is build similar to a database table or <abbr title="comma seperated file">CSV</abbr>. Both edge and node data is defined in a single file, each initiated by their respective headers. Each element (i.e. node or edge) is on a line and values are separated by coma.Node definition is started by "nodedef> name" and edge definition by "edgedef> name". 

The pre-defined columns in the node definition are :    
> *    x – a double representing the node’s x location (default: 0.0) 
> *    y – a double representing the node’s y location (default: 0.0) 
> *    visible – a boolean indicating if the node should be displayed (default: true) 
> *    color – a string, the default color of the node (default: “DefaultValue”). You can also quote an rgb triplet (e.g. “124,234,222”) 
> *    fixed – boolean, can the node be moved? (default: true) 
> *    style – an int indicating which style of node to use (default: 1).  Currently GUESS maps: rectangle = 1, ellipse = 2, rounded rectangle = 3, text inside a rectangle = 4, text inside an ellipse = 5, text inside a rounded rectangle = 6, and an image = 7 
> *    width – double, node width (default: 0.0) 
> *    height – double, node height (default: 0.0) 
> *    label – string, a label for the node in the visualization (default is "DefaultValue") 
> *    labelvisible – boolean, should we show the label? (default: true)  
> *    image – string, a filename of the image to use if the node style = 7       

The pre-defined columns in the edge definition are :
>    *  visible – a boolean indicating if the edge should be displayed (default: true) 
>    *  color – a string, the default color of the node (default: “DefaultValue”).   
>    *  weight – a double indicating the edge weight (default: 0.0) 
>    *  width – double, node width (default: 0.0) 
>    *  directed – boolean, indicating edge directionality (default: true). If true, this will assume node1 is the source and node2 is the destination. 
>    *  label – string, a label for the node in the visualization (default is "DefaultValue") 
>    *  labelvisible – boolean, should we show the label? (default: true) 
---


### Example
    nodedef>name VARCHAR,label VARCHAR
    s1,Site number 1
    s2,Site number 2
    s3,Site number 3
    edgedef>node1 VARCHAR,node2 VARCHAR, weight DOUBLE
    s1,s2,1.2341
    s2,s3,0.453
    s3,s2, 2.34
    s3,s1, 0.871
---
### Reading GDF files
To read GDF files, just use the ofFile function located in the gdf module of the FSharp.FGL.IO namespace. It does not need anything but the file path ans will return the vertices and edges as a vertex list, edge list tupel.


    open Aether
    open FSharp.FGL.IO
    gdf.fromFile @"C:\YourPathString"
Additionally, you can use the ofSeq function instead of ofFile to directly transform a sequence to a vertex list, edge list tupel.
    
    open Aether
    open FSharp.FGL.IO
    gdf.fromSeq (nodedef>name VARCHAR,label VARCHAR;s1,Site number 1;edgedef>node1 VARCHAR,node2 VARCHAR, weight DOUBLE;s1,s2,1.2341)