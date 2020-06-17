In Amphisbaena, data is stored as one of two kinds of objects. These objects are *containers* and *elements*. These objects enable the implementation of a tree data structure as described in [Data Storage](https://github.com/SRSTLCI/amphisbaena/wiki/Data-Storage). A single container behaves as the root of the structure, which then contains further containers and elements. 

Containers and elements share many of the same functions:
* Both Containers and Elements have a name.
* They have attribute/element pairs, much like in XML.
* They can contain other Containers and Elements.
* They both export themselves and their contents as formatted XML.

However, where they differ is in how they are used: 
* **Containers are made to enable the traversal of data within itself, its ancestors, and its descendants.** Containers are expected to contain a lot more data than simply their names, attributes, and text information.
* By contrast, **Elements enclose simple data, such as string and attributes.** While they may contain other Elements or Containers, they are not optimized to contain large amounts of data themselves, and are best suited to simple text and attributes.