There are different approaches to building software. For the purpose of what I've been talking to my colleague, I'll say: 2 fundamentals ways of coding the software. 
1. Procedural
Procedural programming thinks to see building software the same way you would build a cake. You think more so sequentially what are the things needed and what actions you take one after the other. You think in terms of functions and what those functions do. 
Procedural works best for small projects. But for big projects and working in group, it's difficult to think in terms of functions. It's difficult for people to wrap their minds around the software or for programmers joining the effort on the project. 

2. Object-Oriented
Object-Oriented programming is different. The approach is to see the software to be built as a collaboration of objects working together to accomplish something. It's easy for us to think that way. The world around us is already composed of objects. If we are building a car, we can see a car as consisting of different objects or components that work together. 
Let's dive a bit more about what an object is. An object has different attributes or properties. For example, size, shape, color, weight. 
An object also exhibit behaviors. For an example, a car accelerates, turns. 

The principal unit of thought in procedural programming is a function. In OOP, the central unit of thought is a class that might have properties and might have behaviors. 

A class is a data type: a data type more complex than a string or an int. A class serves the purpose of wrapping up an object's attributes and operations. We speak of encapsulation: possibly having these two elements in a class. 

Information Hiding
Something that an object provides is the ability to collaborate with other classes without exposing how things are done. The implementation details are hidden. For example, .NET has the DateTime class. That class has a property that gives the current time. DateTime.Now. But we don't know how this is calculated. That is not our business. 
[I'll find a better example for this]