# The problem

Verification is a fundamental task in the chip design process. KLayout basically offers a good basis for verification as it already includes a capable layout database, a lot of algorithms for layout extraction and verification and an integrated error review environment. 

Two important verification methods are addressed here:

 * Design rule check (DRC)
 * Schematic extraction plus schematic compare. Both steps form layout vs. schematic verification (LVS)

KLayout supports DRC verification to some extent:

 * The most important methods are provided (boolean operations, sizing, measurement, edge operations)
 * The functionality provided seems to be sufficient in general, but has some weaknesses - e.g. in the area of width/space dependent rules. Rules involving connectivity are not available.
 * The engine is flat meaning it does not take advantage of the hierarchical structure of a layout. All operations will be performed in the top-level cell. To mitigate memory consumption and performance issues, the area can be split into parts which are computed individually (tiling)

LVS is not available. The only functionality related to connectivity extraction is the net tracer. This tool allows deriving all shapes connected to a see shape. This is a very basic form of netlist extraction. As the net tracer can be scripted it is basically possible to perform connectivity extraction net by net and finally forming a netlist. However, this approach is clumsy and not readily available. In addition, the incremental netlist extraction algorithm suffers from performance issues on very large nets (i.e. power nets).

The enhanced verification base project is supposed to deal with these shortcomings. 

# Basic plan

The basic plan is this:

 * Enhance the layout engine to support hierarchical operations. This should improve performance and allows generating device recognition shapes down in the hierarchy. This should basically enable hierarchical device extraction.
 * Provide a "all in once" connectivity extraction tool. This tool can be based on the hierarchical algorithms prepared in the first step. A representation for the hierarchical netlist is required.
 * Provide readers and writers for the netlist to and from external file formats (initially SPICE)
 * Provide netlist vs. netlist compare rendering an LVS

In contrast to the flat operations provided so far, the new verification base operates in "deep" mode. Hence the name "Deep Verification Base" (DVB).

# Detailed plan for the hierarchical enhancements of the layout engine

The layout engine is based on the Region, Edges and EdgePairs classes. Currently those are monolithic structures, but after some refactoring they can be used as providers for the hierarchical algorithms.

 * Implement delegates to represent empty, flat, as-if-flat original and (new) deep collections
 * The deep collections utilize temporary layouts to store the shapes, edges and edge pairs away from the original layouts. This is required, as some operations will modify or optimize the original shapes and we don't want to destroy the original data. The temporary layouts are kept in the "deep shape store".
 * Operations acting on the new deep collections will utilize a hierarchical processor instead of the flat one. Not all operations will be migrated to hierarchical processing mode initially. Top priority are boolean polygon-vs-polygon and polygon-vs-edge operations as they are required mainly for device recognition.
 * When writing the deep collection data back to the original layout, hierarchy mapping from the temporary store to the original layout's hierarchy has to happen. KLayout already provides several methods to implement this mapping. 
 * Not all operations will be 

Finally, the suggested use model can be 

```
# A sample DRC script using deep mode

l1 = input(1, 0)
l2 = input(2, 0)

# enable deep mode
deep

(l1 - l2).output(100, 0)
```

Deep mode can basically be combined with tiling. In this case, the tiles form hierarchical clips. In other words, tiling will happen before the hierarchical processor comes into play. 

## The hierarchical engine

...






