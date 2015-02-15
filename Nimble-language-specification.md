# Nimble language specification

## Variables, Arrays, Objects, Memory allocation

Variables are statically-typed, with the exception of using void and recasting to produce a variable with flexibility to store different types of data. The following is a list of primitives: void, int, float, double, char. Nimble also includes the base object: string.

Variables are defined and initialised with the following syntax:
`int variable = 0;`


Arrays are defined and initialised as following:
`char array[2] = {'a', 'z'};
`
Objects can be declared as following:
`string* str = new string();`

Objects can be de-allocated as shown:
`delete object;`

##Conditional statements, logic and blocks

Conditional statements are very similar to languages such as C++, Java and other popular languages.

The if statement syntax is as following(also shows the use of braces with blocks of code):
`if(condition == true)
{
    //execute code here
}
`
##Loops

The loops are taken as well from popular constructs found through many well known languages.

For loop has a very different syntactical uses, looping through a condition is as seen below:
`for(int i = 0;i < 10; i++)
{
    //execute code here
}
`

For can also loop through elements:
`for(string str in arrayString)
{
    //execute code for each string element
}
`

For loop can also execute by specifying a range of numbers:
`for(int i in 1..100)
{
    //execute code here for each number
}
`

While loop can also execute a loop based on a conditional:
`while(condition == true)
{
    //execute code here until condition == false
}
`

Do while loops also exist to execute code before checking the conditional to see if it needs to continue executing:
`do
{
    //execute code here for each number
}while(condition == true)
`

##Import, using and packages

Importing exists to utilise existing libraries whether system or third-party to pull in existing code for use.

Import syntax and Using syntax is as seen below. Specifying using allows to you directly use the class without specifying which library it comes from:
`import io;
using io;
`

Packaging is used to wrap libraries up to be imported from easily. Packaging is shown as below:
```package io;

//io library code below
```

##Functions

Functions are statically-typed, able to return data.

An example of a function is seen below which returns a number:
`int addNumbers(int paramOne, int paramTwo)
{
    return (paramOne + paramTwo);
}
`
##Classes, Inheritance

Classes are very similar to Java constructs using objective-C type properties.

Class definition as found below:
`
public Plane
{
    property string withProperty model;
    property string withProperty brand;
    private string privateString;
    public string publicString;
}
`

property keyword defines a field with getter and setter properties automatically.

Class Inheritance is seen below:
`
public Airbus : Plane
{
    property int seats;
}
`
Airbus class inherits from the plane class and also adds an additional member: seats.



##Error Handling

Error handling is based of C++ constructs and involves a simple: try, catch and throw system.

Try and catch code can be seen below:
`try
{
    //code to execute which can possibly error
}
catch(Error error)
{
    //handle error here
}
`

The following is an example of how to use the throw command:
`void ProneToError()
{
    throw new Error("error string here.");
}
`
##Templates

Templates are similar to C++ constructs.

The following is an example of a list template class:
`
List<string> stringList = new List<string>();
`

Templates are defined as following:

`
template <typename Type>
void outputData(Type data) 
{
    data.toString();
}
`