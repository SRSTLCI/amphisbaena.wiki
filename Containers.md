A *container*, in analogy to XML, is like a pair of tags that can contain other tags or content. This concept can be implemented in most programming languages similar to the following code in Java:

```
class Amphisbaena_Container {
	String name = “container”;
	ArrayList<Amphisbaena_Container> containers = new ArrayList<Amphisbaena_Container>();
	ArrayList<Amphisbaena_Element> elements = new ArrayList<Amphisbaena_Element>();
	HashMap<String, Integer> attributes = new HashMap<>();
}
```

Containers must be able to contain other containers, elements, and its attributes.

More broadly, a *container* is a term used to refer to imported data held as an object type in a programming language. XML enclosures can be transformed into an Amphisbaena Container, with all of its enclosed data in turn converted to Containers and Elements. The lowest level container resulting from an XML file should be flagged as a *root container*, as per the ideal of a tree data structure.