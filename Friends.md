# 2143-OOP

***
<p align="right">Friends </p>

***
In OOP, friends are classes or objects that have been granted access to another class's private or protected members. Friends are not members of the class they access, so they are not subject to the class's access control rules. The concept of friends is controversial, and many programming languages do not support it. One example of when you might use friends is if you have a class that represents a bank account. This class might have private member variables holding the account balance and number. 

\
\
You might also have a class that represents a bank teller. This class would need to access the account balance to do its job, but you wouldn't want just any old object to be able to access that information. So, you could make the teller class a friend of the account class. This would allow the teller class to access the account's private data, but no other objects would have that ability.

\
\
     class Node {
\
          private:
\
	     int key;
\
	    Node* next;
\
	  // access private members of Node
\
	 friend class LinkedList;
\
   };
