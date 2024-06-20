# What is constructor overloading?
 When more than one constructor is defined in a class ,then it is called constructor overloading or use of multiple constructor in a class

 the ability to define multiple constructors within a class, each with a different parameter list.

 Ex:

class Test { Test() {}; Test(int a) {}; Test() {int a, int b} }

### How to use it?
 To use constructor overloading in your code, you can define multiple constructors within a class, each with a different parameter list. Then, when you create an object of that class, you can choose which constructor to use based on the arguments you provide  Ex:

public class MyClass { private int value;

  public MyClass() {
       value = 0;
}

public MyClass(int v) {
    value = v;
}

public MyClass(int v1, int v2) {
    value = v1 + v2;
}
}

### Benefits of constructor overloading:

 As construction overloading enables the creation of the object of a specific class in several ways, it is most commonly used in Java programs based on the requirement of the programmer. With the use of constructor overloading, objects can be initialized with different data types.

 Consider that an object with three class instance variables is taken as an example where a particular value is to be assigned to the second instance variable and the other variables are to be assigned default values. This can be accomplished by the declaration of multiple constructors according to the different signatures in the constituent class.

