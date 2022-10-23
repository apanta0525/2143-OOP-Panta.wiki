2143-OOP

***
<p align="right">Composition</p>

***
Composition is a powerful technique for structuring software systems. It is a way to achieve code reuse and to make it easier to develop and maintain software systems. The key idea behind composition is to have a class that represents a whole object and to have other classes that represent the parts of that object. For example, consider a class that represents a car. This class would have data members representing the engine, the tires, the body, etc. The class would also have member functions that operate on these data members. Suppose we want to add a new feature to our car class. We want to be able to change the color of the Car. We could add a member function to our car class that takes a color as an input and then changes the Car's color.
\
\
However, this approach has a couple of problems. First, it violates the principle of encapsulation. The car class should not be responsible for knowing how to change its color. Second, it is not very reusable. What if we want to add a new class that represents a truck? We would have to duplicate the code that changes the Car's color. A better approach would be to use composition. We would create a new class that represents a color. This class would have a member function that changes the color of an object. We would then modify our car class to have a data member that is an instance of the color class. Now, when we want to change the color of our Car, we simply call the member function of the color class. This is much more reusable and keeps our car class clean and well-encapsulated.
\
\
\
![COMP](https://user-images.githubusercontent.com/112501963/197410661-e3d33b0d-8998-4e4e-985c-e6d0bc53987b.png)
