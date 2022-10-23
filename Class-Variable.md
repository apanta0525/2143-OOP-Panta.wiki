# 2143-OOP

***
<p align="right">Class Variable</p>

***
A class variable is a variable that is shared by all instances of a class. Class variables are defined in a class definition, and subclasses inherit their values. For example, consider a class called Vehicle with a variable named numVehicles. 


The numVehicles class variable is inherited by subclasses of Vehicle. When a new Vehicle object is created, the numVehicles class variable is incremented by one.

\
_Example_

\
 class class_name(){  


    string var_name


         int **age** = 5

        int addAge(int myage){

           return **age** + myage
 
        }

       int getAge(){

           return **age**

      }

 }