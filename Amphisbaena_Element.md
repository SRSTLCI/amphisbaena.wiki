`Amphisbaena_Element` is an implementation of the Element concept in Swift 5. The class definition can be found here on GitHub: [Link](https://github.com/SRSTLCI/amphisbaena/blob/master/Amphisbaena/Amphisbaena%20Basic%20Types/Amphisbaena_Element.swift)

* Use `elementName` to name this element, and `elementAttributes` to set its attributes.
* Append instances of this class using a Container's `addElement()` function.
* `addElement()`, `getAttributes()`, and `getFirstElement()` behave as they do for `Amphisbaena_Container`.
* In general, expect similar functionality as `Amphisbaena_Container`, but it does not respond to functions that specifically call for a container, and lacks some data traversal capabilities of a container.
* Conforms to `NSCopying` to allow for copying Containers.