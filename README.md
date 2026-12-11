# Friend Function and Operator Overloading in C++

## 1. Introduction

C++ is an object-oriented programming language that supports several important features to make programming easier and more flexible.

Friend Function and Operator Overloading are two important features of C++.

A Friend Function allows a non-member function to access the private and protected members of a class.

Operator Overloading allows existing operators to perform operations on user-defined data types such as class objects.

These features improve code readability and provide flexibility in object-oriented programming.

## 2. Friend Function

### Definition

A friend function is a non-member function that can access the private and protected members of a class. It is declared inside the class using the `friend` keyword.

### Syntax

```cpp
class ClassName {
private:
    int data;

public:
    friend void display(ClassName obj);
};
```

### Characteristics of Friend Function

1. A friend function is not a member of the class.
2. It is declared using the `friend` keyword.
3. It can access private and protected members of a class.
4. It is defined outside the class.
5. It is called like a normal function.
6. It does not have a `this` pointer.

### Example of Friend Function

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int marks;

public:
    Student() {
        marks = 85;
    }

    friend void display(Student s);
};

void display(Student s) {
    cout << "Student Marks: " << s.marks << endl;
}

int main() {
    Student s1;
    display(s1);

    return 0;
}
```

### Output

```text
Student Marks: 85
```

### Explanation

In this program, `marks` is a private data member of the Student class. The `display()` function is declared as a friend function. Therefore, it can access the private variable `marks` and display its value.

## 3. Operator Overloading

### Definition

Operator Overloading is a feature of C++ that allows existing operators to be redefined to perform operations on user-defined data types.

For example, the `+` operator normally adds two numbers. By using operator overloading, we can also use it to add two objects.

### Syntax

```cpp
return_type operator symbol (arguments) {
    // Function body
}
```

### Advantages of Operator Overloading

1. It makes programs easier to read.
2. It allows operators to work with objects.
3. It improves code readability.
4. It makes mathematical operations on objects easier.
5. It supports compile-time polymorphism.

## 4. Types of Operator Overloading

There are two main types of operator overloading:

- Unary Operator Overloading
- Binary Operator Overloading

### 4.1 Unary Operator Overloading

A unary operator operates on only one operand.

Examples: `++`, `--`, `!`, unary `-`.

### Example: Overloading Increment Operator (++)

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int value;

public:
    Number(int v) {
        value = v;
    }

    void operator ++ () {
        ++value;
    }

    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Number n(10);

    ++n;
    n.display();

    return 0;
}
```

### Output

```text
Value: 11
```

### Explanation

An object `n` is created with the initial value 10. When the increment operator `++` is applied, the overloaded function increases the value by 1. Finally, the result 11 is displayed.

### 4.2 Binary Operator Overloading

A binary operator operates on two operands.

Examples: `+`, `-`, `*`, `/`, `==`.

### Example: Addition of Two Objects

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int value;

public:
    Number(int v) {
        value = v;
    }

    Number operator + (Number obj) {
        return Number(value + obj.value);
    }

    void display() {
        cout << "Result: " << value << endl;
    }
};

int main() {
    Number n1(10), n2(20);

    Number n3 = n1 + n2;

    n3.display();

    return 0;
}
```

### Output

```text
Result: 30
```

### Explanation

Two objects are created with values 10 and 20. The overloaded `+` operator adds their values and returns a new object containing the result 30.

## 5. Operator Overloading Using Friend Function

A friend function can also be used to overload operators. In this case, the operator function is not a member of the class but can access its private members through friendship.

### Example

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int value;

public:
    Number(int v) {
        value = v;
    }

    friend Number operator + (Number n1, Number n2);

    void display() {
        cout << "Sum: " << value << endl;
    }
};

Number operator + (Number n1, Number n2) {
    return Number(n1.value + n2.value);
}

int main() {
    Number a(15), b(25);

    Number c = a + b;

    c.display();

    return 0;
}
```

### Output

```text
Sum: 40
```

### Explanation

The `operator +` function is declared as a friend inside the class. It accesses the private data members of both objects and adds their values. The result is returned as a new object and displayed.

## 6. Figures and Diagrams

### Working Process of Friend Function

```text
       Start
         |
         v
    Create Object
         |
         v
 Call Friend Function
         |
         v
 Access Private Members
         |
         v
   Display Result
         |
         v
        End
```

### Working Process of Operator Overloading

```text
       Start
         |
         v
   Create Two Objects
         |
         v
 Apply Overloaded Operator
         |
         v
 Call Operator Function
         |
         v
  Perform Operation
         |
         v
   Return Result
         |
         v
       Display
         |
         v
        End
```

## 7. Limitations of Operator Overloading

1. Not all operators can be overloaded.
2. Operator precedence cannot be changed.
3. Operator associativity cannot be changed.
4. New operators cannot be created.
5. Operators such as `::`, `.`, `.*`, and `?:` cannot be overloaded.

## 8. Conclusion

Friend Function and Operator Overloading are important features of C++ programming.

A friend function allows a non-member function to access private and protected class members. Operator overloading allows existing operators to perform operations on user-defined objects.

These features make C++ programs more flexible, readable, and useful for object-oriented programming.

## 9. References

1. Bjarne Stroustrup, *The C++ Programming Language*.
2. [LearnCpp – Classes and Objects](https://www.learncpp.com/)
3. [GeeksforGeeks – Friend Function in C++](https://www.geeksforgeeks.org/friend-class-function-cpp/)
4. [GeeksforGeeks – Operator Overloading in C++](https://www.geeksforgeeks.org/operator-overloading-cpp/)
5. [cplusplus.com – Classes](https://cplusplus.com/doc/tutorial/classes2/)
