Both Elements and Containers conform to a Swift protocol named `AmphisbaenaXMLTaggable`. This protocol provides a blueprint for most of the features of Elements and Containers. This allows, in certain situations, for Elements and Containers to be used interchangeably where appropriate, such as generating XML.

The protocol definition for `AmphisbaenaXMLTaggable` is provided here: [Link](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Basic%20Types/AmphisbaenaXMLTaggable.swift)

* The function `generateXML()` does what it says on the tin: it creates an XML representation of the class conforming to the protocol and returns it as a string. The implication is that it will create XML of itself and all of its containing objects in the `elementEnclosing` array variable. Using this from a root container should therefore produce the XML of the entire data tree.
* `getAttributes()` should provide a copy of the `elementAttributes` variable.
* `getAttribute(attributeName: String)` returns an optional string. It will return the value of the attribute named `attributeName`, and will return `nil` otherwise.
* `elementIndentLevel` is a public variable that adds a tab indent before each line generated for `generateXML()` for each increment counted by this variable.
* `elementEnclosing` is a list of other `AmphisbaenaXMLTaggable` conforming instances. This is an ordered array, so order is maintained as you add to it.
* `elementParent` is a reference to the parent of the instance of this class. This should be implemented as a `weak` variable to prevent memory issues.
* `searchForAncestor()` attempts to find an ancestor with a specific name. This can be useful if you want to find an ancestor with a certain name that contains this object. There is another version which implements the `withAttribute` and `ofValue` to narrow it down in the instances where ancestors may share a name.
* `getAllAncestors()` should return an array of `AmphisbaenaXMLTaggable` that gives you all of this instance's ancestors in order of closest relative.
* `preferredAttributeOrder` is an array of strings that provide a preferred order of attributes when rendering XML. This has no meaning to Amphisbaena itself, but becomes useful if you want your attributes to have a consistent displayed order.