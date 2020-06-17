The act of parsing an XML document is well-documented for a variety of programming languages and will not be covered in detail here. 

For creating an Amphisbaena Container from an existing XML file, it is recommended you create a custom parsing class for each Amphisbaena Container that represents a specific XML file, and have the resulting container match the structure of the original file as closely as possible.

It is also possible to parse something that is not an XML file into an XML file with Amphisbaena, by transforming data found in the original file into Amphisbaena Containers, and then calling `generateXML()` from the root container.

Several examples of parsing classes used by the `Amphisbaena` app written in Swift 5 are below. They all perform the similar act of taking an existing file and converting it into an Amphisbaena root container.

* [`Amphisbaena_ELANParser`](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Specific%20Types/ELAN/Amphisbaena_ELANParser.swift) → `Amphisbaena_ELANContainer` (XML to Container)
* [`Amphisbaena_FlexTextParser`](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Specific%20Types/FLExText/Amphisbaena_FlexTextParser.swift) → `Amphisbaena_FlexTextContainer`] (XML to Container)
* [`Amphisbaena_TEITagParser`](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Specific%20Types/Transkribus%20TEI/Amphisbaena_TEITagParser.swift) → `Amphisbaena_TEITagContainer`] (CSV to Container)
* [`Amphisbaena_TranskribusTEIParser`](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Specific%20Types/Transkribus%20TEI/Amphisbaena_TranskribusTEIContainer.swift) → `Amphisbaena_TranskribusTEIContainer`] (XML to Container)
* [`Amphisbaena_WordLinksParser`](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Specific%20Types/Word%20Links/Amphisbaena_WordLinksParser.swift) → `Amphisbaena_WordLinksContainer`] (XML to Container)