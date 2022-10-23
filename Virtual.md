# 2143-OOP

***
Virtual

***

A virtual function or virtual method is a function or method whose behavior can be overridden within an inheriting class by a function with the same signature. This concept is an important part of the polymorphism portion of the OOP paradigm. For example, given a base class Shape with a virtual function draw(), subclasses such as Circle and Rectangle can override draw() to provide their implementation. 
\
\
\
When an object of either of those subclasses is created, the appropriate version of draw() is called, based on the actual type of the object, allowing the object to be drawn as a circle or rectangle, respectively. Virtual functions are often used to implement polymorphic behavior, whereby objects of different types can be used interchangeably. Each object can be treated as an instance of the base class and invoke the virtual function, which will execute the appropriate code to that particular object's type.

\
\
![LLLL](https://user-images.githubusercontent.com/112501963/197415367-9fafff35-6c42-4410-af3a-f8b142e08da0.png)
