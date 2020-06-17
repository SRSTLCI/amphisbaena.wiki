An *element*, by contrast to a [container](https://github.com/SRSTLCI/amphisbaena/wiki/Containers), is analogous to the text content and its accompanying attributes in an XML file. Elements should only hold simple data and its attributes. This can be implemented in most programming languages similar to the following code in Java:

```
class Amphisbaena_Element {
    String name = “element”;
    String content = “Element content here.”;
    HashMap<String, Integer> attributes = new HashMap<>();
}
```

Elements mostly contain text information with accompanying attributes. Elements are more suitable for simple representations of data, unlike containers, which may contain large structures of data within them.

Element *content* is always an alphanumeric string. Amphisbaena does not recognize any other data type for content, as typically most numbers and other values are not as meaningful for storage as a text document. Scripts may be written around Amphisbaena elements and containers that convert strings to numerical values as needed, but Amphisbaena elements and containers must themselves store its data as strings.