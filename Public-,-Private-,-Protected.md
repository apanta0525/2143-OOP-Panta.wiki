# 2143-OOP

***

Public / Private / Protected


***

There are three access modifiers: public, private, and protected. Public: This is the most permissive access level. A member declared as public can be accessed from anywhere within the program. Private: This is the least permissive access level. A member declared as private can only be accessed from within the same class. Protected: This access level is similar to private, but with one exception. A member declared as protected can also be accessed from derived classes. For example, let's say we have a class called Animal. We want to make the name and age of the Animal private, but we want the weight to be protected so that derived classes can access it. We would declare it as follows





class Animal { 
\
private: 
\
string name; 
\
int age; 

\
protected: 
int weight; 

public: 

void setName(string); 

void setAge(int); 

void setWeight(int); 

string getName(); 

int getAge(); 

int getWeight(); 

}; 

In this example, the name and age can only be accessed from within the Animal class, but the weight can be accessed from derived classes.
