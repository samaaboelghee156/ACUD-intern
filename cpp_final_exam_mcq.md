# C++ Final Exam - Multiple Choice Questions
## Based on Lab 1-6 Concepts

---

## **Lab 1: Fundamentals (Data Types, I/O, Control Flow)**

### **Question 1: Data Types**
What is the range of an `unsigned int` on a system where `int` is 4 bytes?
- A) -2,147,483,648 to 2,147,483,647
- B) 0 to 2,147,483,647
- C) 0 to 4,294,967,295
- D) -4,294,967,295 to 4,294,967,295

**Answer: C**

---

### **Question 2: Type Modifiers**
Which of the following statements is TRUE about the `unsigned` modifier?
- A) It allows storing negative numbers
- B) It doubles the positive range compared to signed types
- C) It reduces memory usage by half
- D) It is only applicable to floating-point types

**Answer: B**

---

### **Question 3: Variable Naming**
Which of the following is a VALID variable name in C++?
- A) 2ndValue
- B) my-variable
- C) _totalSum
- D) class

**Answer: C**

---

### **Question 4: Input with cin**
What happens when you use `cin >>` to read a string that contains spaces?
- A) It reads the entire string including spaces
- B) It stops reading at the first whitespace
- C) It throws a compilation error
- D) It reads only the spaces

**Answer: B**

---

### **Question 5: Switch Statement**
What happens if you forget to include a `break` statement in a switch case?
- A) Compilation error occurs
- B) The program crashes
- C) Execution falls through to the next case
- D) The switch statement exits automatically

**Answer: C**

---

### **Question 6: Loop Execution**
Which loop ALWAYS executes its body at least once?
- A) for loop
- B) while loop
- C) do-while loop
- D) All loops execute at least once

**Answer: C**

---

### **Question 7: Data Type Size**
Which data type typically uses 8 bytes of memory?
- A) float
- B) int
- C) double
- D) char

**Answer: C**

---

### **Question 8: Character Storage**
What is the correct way to store a single character in C++?
- A) char c = "A";
- B) char c = 'A';
- C) string c = 'A';
- D) char c = A;

**Answer: B**

---

### **Question 9: Namespace**
What is the purpose of `using namespace std;`?
- A) It creates a new namespace
- B) It allows using standard library names without the std:: prefix
- C) It is required for all C++ programs
- D) It improves program performance

**Answer: B**

---

### **Question 10: Relational Operators**
Which operator checks if two values are NOT equal?
- A) <>
- B) !=
- C) ~=
- D) =/=

**Answer: B**

---

## **Lab 2 & 3: Functions, Arrays, Strings, and Structures**

### **Question 11: Function Prototype**
When is a function prototype necessary?
- A) Always, for every function
- B) When the function definition appears after its call
- C) Only for recursive functions
- D) Never, it's optional in all cases

**Answer: B**

---

### **Question 12: Pass-by-Reference**
What is the correct syntax for pass-by-reference in C++?
- A) void func(int x)
- B) void func(int *x)
- C) void func(int &x)
- D) void func(ref int x)

**Answer: C**

---

### **Question 13: Pass-by-Value**
In pass-by-value, what happens to the original variable when modified inside the function?
- A) It is modified
- B) It remains unchanged
- C) It causes a compilation error
- D) It becomes undefined

**Answer: B**

---

### **Question 14: Array Indexing**
If an array is declared as `int arr[10];`, what is the valid index range?
- A) 1 to 10
- B) 0 to 10
- C) 0 to 9
- D) 1 to 9

**Answer: C**

---

### **Question 15: Array Passing**
When an array is passed to a function, what actually gets passed?
- A) A copy of the entire array
- B) A pointer to the first element
- C) The size of the array
- D) Nothing, arrays cannot be passed

**Answer: B**

---

### **Question 16: Array Modification**
If you modify an array inside a function, does it affect the original array?
- A) No, because arrays are passed by value
- B) Yes, because arrays decay into pointers
- C) Only if you use pass-by-reference
- D) It depends on the array size

**Answer: B**

---

### **Question 17: C-style Strings**
How are C-style strings terminated?
- A) With a space character
- B) With the null character '\0'
- C) With the newline character '\n'
- D) They are not terminated

**Answer: B**

---

### **Question 18: String Input**
Which function is used to read a whole line including spaces into a C++ string object?
- A) cin >>
- B) cin.get()
- C) getline(cin, str)
- D) scanf()

**Answer: C**

---

### **Question 19: Structure Access**
How do you access members of a structure?
- A) Using the arrow operator (->)
- B) Using the dot operator (.)
- C) Using square brackets []
- D) Using the scope resolution operator (::)

**Answer: B**

---

### **Question 20: Structure Definition**
What is the main purpose of a structure?
- A) To group variables of the same type
- B) To group variables of different types
- C) To create dynamic arrays
- D) To implement inheritance

**Answer: B**

---

## **Lab 4: Object-Oriented Programming (OOP)**

### **Question 21: Class vs Struct**
What is the default access specifier for members in a class?
- A) public
- B) private
- C) protected
- D) No default, must be specified

**Answer: B**

---

### **Question 22: Struct Default Access**
What is the default access specifier for members in a struct?
- A) public
- B) private
- C) protected
- D) No default, must be specified

**Answer: A**

---

### **Question 23: Encapsulation**
Which access specifier is used to implement data hiding (encapsulation)?
- A) public
- B) private
- C) protected
- D) static

**Answer: B**

---

### **Question 24: Constructor**
When is a constructor automatically called?
- A) When an object is destroyed
- B) When an object is created
- C) When a member function is called
- D) When the program starts

**Answer: B**

---

### **Question 25: Default Constructor**
What happens if you don't write any constructor for a class?
- A) Compilation error occurs
- B) The compiler provides a default constructor
- C) Objects cannot be created
- D) All members are left uninitialized

**Answer: B**

---

### **Question 26: Copy Constructor**
What is the correct syntax for a copy constructor?
- A) ClassName(ClassName obj)
- B) ClassName(const ClassName &obj)
- C) ClassName(ClassName *obj)
- D) ClassName(&obj)

**Answer: B**

---

### **Question 27: Getters**
What is the purpose of a getter function?
- A) To modify private member variables
- B) To return the value of a private member variable
- C) To delete an object
- D) To create a new object

**Answer: B**

---

### **Question 28: Setters**
What is the purpose of a setter function?
- A) To return the value of a private member variable
- B) To modify private member variables with validation
- C) To initialize static members
- D) To destroy an object

**Answer: B**

---

### **Question 29: Inheritance Syntax**
What is the correct syntax for public inheritance?
- A) class Derived extends Base
- B) class Derived : public Base
- C) class Derived inherits Base
- D) class Derived -> Base

**Answer: B**

---

### **Question 30: Inheritance Relationship**
In the statement `class PreferredCustomer : public CustomerData`, what relationship exists?
- A) PreferredCustomer has-a CustomerData
- B) PreferredCustomer is-a CustomerData
- C) CustomerData is-a PreferredCustomer
- D) No relationship exists

**Answer: B**

---

### **Question 31: Protected Access**
Where can protected members be accessed?
- A) Only within the class itself
- B) Anywhere in the program
- C) Within the class and derived classes
- D) Only in friend functions

**Answer: C**

---

### **Question 32: Private Members in Inheritance**
Can a derived class directly access private members of the base class?
- A) Yes, always
- B) No, never
- C) Only with public inheritance
- D) Only with protected inheritance

**Answer: B**

---

## **Lab 5: Standard Template Library (STL)**

### **Question 33: Vector Access**
Which STL container provides fast random access?
- A) list
- B) stack
- C) vector
- D) queue

**Answer: C**

---

### **Question 34: List Characteristics**
What type of data structure is a list in STL?
- A) Dynamic array
- B) Doubly-linked list
- C) Singly-linked list
- D) Binary tree

**Answer: B**

---

### **Question 35: Vector Operations**
Which function adds an element to the end of a vector?
- A) .push_front()
- B) .insert()
- C) .push_back()
- D) .add()

**Answer: C**

---

### **Question 36: Stack Order**
What ordering principle does a stack follow?
- A) FIFO (First-In, First-Out)
- B) LIFO (Last-In, First-Out)
- C) Random access
- D) Sorted order

**Answer: B**

---

### **Question 37: Queue Order**
What ordering principle does a queue follow?
- A) FIFO (First-In, First-Out)
- B) LIFO (Last-In, First-Out)
- C) Random access
- D) Sorted order

**Answer: A**

---

### **Question 38: Stack Pop**
What does the `.pop()` function return in a stack?
- A) The top element
- B) The bottom element
- C) void (nothing)
- D) A boolean value

**Answer: C**

---

### **Question 39: Stack Top**
Which function returns the top element of a stack without removing it?
- A) .pop()
- B) .top()
- C) .peek()
- D) .front()

**Answer: B**

---

### **Question 40: Queue Operations**
Which function removes an element from the front of a queue?
- A) .pop()
- B) .pop_front()
- C) .remove()
- D) .dequeue()

**Answer: A**

---

### **Question 41: List Random Access**
Can you use the `[]` operator for random access in a list?
- A) Yes, it's the fastest way
- B) No, lists don't support random access
- C) Only for the first element
- D) Only if the list is sorted

**Answer: B**

---

### **Question 42: Insertion Performance**
Which container is fastest for insertion in the middle?
- A) vector
- B) list
- C) stack
- D) queue

**Answer: B**

---

### **Question 43: Vector vs List**
When should you use a vector instead of a list?
- A) When you need frequent insertions in the middle
- B) When you need fast random access
- C) When you need sequential access only
- D) When memory is limited

**Answer: B**

---

### **Question 44: Queue Front**
Which function returns the front element of a queue?
- A) .top()
- B) .front()
- C) .first()
- D) .begin()

**Answer: B**

---

## **Lab 6: Operator Overloading & Friend Functions**

### **Question 45: Operator Overloading Purpose**
What is the purpose of operator overloading?
- A) To create new operators
- B) To redefine operators for user-defined types
- C) To improve program performance
- D) To reduce code size

**Answer: B**

---

### **Question 46: Operator Overloading Syntax**
What is the correct syntax for overloading the + operator?
- A) void plus(const ClassName &obj)
- B) ClassName operator+(const ClassName &obj)
- C) ClassName add(const ClassName &obj)
- D) operator +(const ClassName &obj)

**Answer: B**

---

### **Question 47: Prefix Increment**
What is the correct syntax for overloading the prefix increment operator (++obj)?
- A) void operator++(int)
- B) void operator++()
- C) void operator++(prefix)
- D) void prefix_operator++()

**Answer: B**

---

### **Question 48: Postfix Increment**
What is the correct syntax for overloading the postfix increment operator (obj++)?
- A) void operator++()
- B) void operator++(int)
- C) void operator++(postfix)
- D) void postfix_operator++()

**Answer: B**

---

### **Question 49: Postfix Dummy Parameter**
What is the purpose of the `int` parameter in postfix operator overloading?
- A) It stores the increment value
- B) It's a dummy parameter to distinguish from prefix
- C) It specifies the number of increments
- D) It's required by the compiler for all operators

**Answer: B**

---

### **Question 50: Binary Operator**
In the expression `obj1 + obj2`, which object calls the overloaded + operator?
- A) obj2
- B) obj1
- C) Both objects
- D) Neither, it's a global function

**Answer: B**

---

### **Question 51: Friend Function**
What is a friend function?
- A) A member function of the class
- B) A non-member function with access to private members
- C) A function that can only access public members
- D) A static member function

**Answer: B**

---

### **Question 52: Friend Function Declaration**
Where is a friend function declared?
- A) Outside the class only
- B) Inside the class with the friend keyword
- C) In a separate header file
- D) In the main function

**Answer: B**

---

### **Question 53: Friend Function Membership**
Is a friend function a member of the class?
- A) Yes, it's a special member function
- B) No, it's a non-member function
- C) Only if declared as static
- D) It depends on the access specifier

**Answer: B**

---

### **Question 54: Friend Class**
If class B is a friend of class A, what can class B do?
- A) Access only public members of A
- B) Access all members (including private) of A
- C) Inherit from class A
- D) Nothing special

**Answer: B**

---

### **Question 55: Friend Class Declaration**
What does `friend class B;` inside class A mean?
- A) Class A is a friend of class B
- B) All methods of class B can access private members of class A
- C) Class B inherits from class A
- D) Class A and B are the same

**Answer: B**

---

## **Mixed Concepts (Comprehensive)**

### **Question 56: Memory Management**
Which container stores elements in contiguous memory locations?
- A) list
- B) vector
- C) stack (depends on underlying container)
- D) B and C

**Answer: D**

---

### **Question 57: Function Return**
What does a function with return type `void` return?
- A) 0
- B) NULL
- C) Nothing
- D) An empty string

**Answer: C**

---

### **Question 58: Const Correctness**
What does the `const` keyword after a member function declaration mean?
- A) The function cannot be called
- B) The function cannot modify member variables
- C) The function is static
- D) The function is private

**Answer: B**

---

### **Question 59: Array Declaration**
What is the correct way to declare an array of 5 integers?
- A) int arr(5);
- B) int arr[5];
- C) array<int> arr(5);
- D) int[5] arr;

**Answer: B**

---

### **Question 60: String Class**
Which header file is required to use the C++ string class?
- A) <iostream>
- B) <cstring>
- C) <string>
- D) <str>

**Answer: C**

---

### **Question 61: Constructor Types**
Which constructor is called when you write `MyClass obj1 = obj2;`?
- A) Default constructor
- B) Parameterized constructor
- C) Copy constructor
- D) Move constructor

**Answer: C**

---

### **Question 62: Inheritance Access**
What happens to public members of a base class in public inheritance?
- A) They become private in derived class
- B) They remain public in derived class
- C) They become protected in derived class
- D) They are not inherited

**Answer: B**

---

### **Question 63: STL Container Choice**
Which container would you use to implement a "undo" feature in a text editor?
- A) queue
- B) vector
- C) stack
- D) list

**Answer: C**

---

### **Question 64: Operator Overloading Limitation**
Can you overload the scope resolution operator (::)?
- A) Yes, like any other operator
- B) No, some operators cannot be overloaded
- C) Only in derived classes
- D) Only as a friend function

**Answer: B**

---

### **Question 65: Data Type Precision**
Which data type provides more precision for decimal numbers?
- A) float
- B) double
- C) int
- D) long int

**Answer: B**

---

### **Question 66: Loop Control**
Which statement is used to skip the current iteration and continue with the next?
- A) break
- B) continue
- C) return
- D) goto

**Answer: B**

---

### **Question 67: Function Overloading**
Can two functions have the same name in C++?
- A) No, never
- B) Yes, if they have different parameter lists
- C) Yes, if they have different return types
- D) Only if they are in different classes

**Answer: B**

---

### **Question 68: Reference Variables**
What is a reference variable?
- A) A copy of another variable
- B) An alias for another variable
- C) A pointer to another variable
- D) A constant variable

**Answer: B**

---

### **Question 69: Static Members**
What is true about static member variables?
- A) Each object has its own copy
- B) They are shared by all objects of the class
- C) They cannot be accessed
- D) They must be private

**Answer: B**

---

### **Question 70: Destructor**
When is a destructor called?
- A) When an object is created
- B) When an object goes out of scope or is deleted
- C) When a member function is called
- D) At the start of the program

**Answer: B**

---

## **Advanced Concepts**

### **Question 71: Virtual Functions**
What keyword is used to enable runtime polymorphism?
- A) static
- B) virtual
- C) override
- D) dynamic

**Answer: B**

---

### **Question 72: Multiple Inheritance**
Can a class inherit from multiple base classes in C++?
- A) No, C++ doesn't support multiple inheritance
- B) Yes, C++ supports multiple inheritance
- C) Only if the base classes are abstract
- D) Only with virtual inheritance

**Answer: B**

---

### **Question 73: Abstract Class**
What makes a class abstract in C++?
- A) Declaring it with the abstract keyword
- B) Having at least one pure virtual function
- C) Having only private members
- D) Having no constructor

**Answer: B**

---

### **Question 74: Pure Virtual Function**
What is the syntax for a pure virtual function?
- A) virtual void func() = 0;
- B) abstract void func();
- C) virtual void func();
- D) pure virtual void func();

**Answer: A**

---

### **Question 75: Template**
What is the purpose of templates in C++?
- A) To create decorative code
- B) To write generic, type-independent code
- C) To improve performance
- D) To enforce type safety

**Answer: B**

---

### **Question 76: Exception Handling**
Which keyword is used to throw an exception?
- A) raise
- B) throw
- C) except
- D) error

**Answer: B**

---

### **Question 77: Try-Catch**
What is the purpose of a try-catch block?
- A) To optimize code
- B) To handle runtime errors gracefully
- C) To declare variables
- D) To create loops

**Answer: B**

---

### **Question 78: Pointer Basics**
What does the `*` operator do when used with a pointer?
- A) Declares a pointer
- B) Dereferences a pointer (accesses the value)
- C) Gets the address
- D) Deletes the pointer

**Answer: B**

---

### **Question 79: Address Operator**
What does the `&` operator do when used with a variable?
- A) Creates a reference
- B) Returns the memory address
- C) Dereferences a pointer
- D) Copies the variable

**Answer: B**

---

### **Question 80: Dynamic Memory**
Which operator is used to allocate memory dynamically?
- A) malloc
- B) alloc
- C) new
- D) create

**Answer: C**

---

### **Question 81: Memory Deallocation**
Which operator is used to free dynamically allocated memory?
- A) free
- B) delete
- C) remove
- D) clear

**Answer: B**

---

### **Question 82: Null Pointer**
What is the modern C++ way to represent a null pointer?
- A) NULL
- B) 0
- C) nullptr
- D) nil

**Answer: C**

---

### **Question 83: Const Pointer**
What does `const int* ptr` mean?
- A) The pointer cannot be changed
- B) The value pointed to cannot be changed
- C) Both pointer and value are constant
- D) Nothing, it's invalid syntax

**Answer: B**

---

### **Question 84: Pointer to Const**
What does `int* const ptr` mean?
- A) The pointer cannot be changed
- B) The value pointed to cannot be changed
- C) Both pointer and value are constant
- D) Nothing, it's invalid syntax

**Answer: A**

---

### **Question 85: Inline Functions**
What is the purpose of inline functions?
- A) To reduce function call overhead
- B) To make code more readable
- C) To enforce encapsulation
- D) To enable recursion

**Answer: A**

---

### **Question 86: Recursion**
What is recursion?
- A) A loop that never ends
- B) A function that calls itself
- C) A function with multiple parameters
- D) A function that returns void

**Answer: B**

---

### **Question 87: Base Case**
What is essential for a recursive function to work correctly?
- A) Multiple parameters
- B) A base case to stop recursion
- C) Global variables
- D) Static variables

**Answer: B**

---

### **Question 88: Function Pointer**
Can you store the address of a function in a pointer?
- A) No, only data can be pointed to
- B) Yes, using function pointers
- C) Only for static functions
- D) Only for inline functions

**Answer: B**

---

### **Question 89: Namespace Purpose**
What is the main purpose of namespaces?
- A) To improve performance
- B) To avoid naming conflicts
- C) To enforce encapsulation
- D) To enable inheritance

**Answer: B**

---

### **Question 90: Scope Resolution**
What is the scope resolution operator in C++?
- A) .
- B) ->
- C) ::
- D) :

**Answer: C**

---

### **Question 91: This Pointer**
What does the `this` pointer refer to?
- A) The base class object
- B) The current object
- C) The previous object
- D) The next object

**Answer: B**

---

### **Question 92: Constructor Initialization List**
What is the advantage of using an initialization list in a constructor?
- A) It's more readable
- B) It's more efficient, especially for const and reference members
- C) It's required by the compiler
- D) It reduces code size

**Answer: B**

---

### **Question 93: Shallow vs Deep Copy**
What is the difference between shallow and deep copy?
- A) Shallow copies pointers, deep copies the data pointed to
- B) Shallow is faster, deep is slower
- C) Shallow is for primitives, deep is for objects
- D) There is no difference

**Answer: A**

---

### **Question 94: Copy Constructor Need**
When is a user-defined copy constructor necessary?
- A) Always
- B) When the class has pointer members
- C) Never, the default is always sufficient
- D) Only for derived classes

**Answer: B**

---

### **Question 95: Operator Precedence**
Which operator has higher precedence?
- A) + (addition)
- B) * (multiplication)
- C) = (assignment)
- D) == (equality)

**Answer: B**

---

### **Question 96: Short Circuit Evaluation**
In the expression `(a && b)`, when is `b` NOT evaluated?
- A) When a is true
- B) When a is false
- C) Always evaluated
- D) Never evaluated

**Answer: B**

---

### **Question 97: Ternary Operator**
What is the syntax of the ternary operator?
- A) condition ? true_value : false_value
- B) condition : true_value ? false_value
- C) if condition then true_value else false_value
- D) condition ? true_value | false_value

**Answer: A**

---

### **Question 98: Sizeof Operator**
What does the `sizeof` operator return?
- A) The value of a variable
- B) The size in bytes of a type or variable
- C) The address of a variable
- D) The number of elements in an array

**Answer: B**

---

### **Question 99: Type Casting**
What is the C++ style cast for converting int to double?
- A) (double)x
- B) double(x)
- C) static_cast<double>(x)
- D) All of the above

**Answer: D** (though C is preferred in modern C++)

---

### **Question 100: Enum**
What is an enumeration (enum) used for?
- A) To create arrays
- B) To define a set of named integer constants
- C) To create classes
- D) To define functions

**Answer: B**

---

## **Answer Key Summary**

1. C  | 21. B | 41. B | 61. C | 81. B
2. B  | 22. A | 42. B | 62. B | 82. C
3. C  | 23. B | 43. B | 63. C | 83. B
4. B  | 24. B | 44. B | 64. B | 84. A
5. C  | 25. B | 45. B | 65. B | 85. A
6. C  | 26. B | 46. B | 66. B | 86. B
7. C  | 27. B | 47. B | 67. B | 87. B
8. B  | 28. B | 48. B | 68. B | 88. B
9. B  | 29. B | 49. B | 69. B | 89. B
10. B | 30. B | 50. B | 70. B | 90. C
11. B | 31. C | 51. B | 71. B | 91. B
12. C | 32. B | 52. B | 72. B | 92. B
13. B | 33. C | 53. B | 73. B | 93. A
14. C | 34. B | 54. B | 74. A | 94. B
15. B | 35. C | 55. B | 75. B | 95. B
16. B | 36. B | 56. D | 76. B | 96. B
17. B | 37. A | 57. C | 77. B | 97. A
18. C | 38. C | 58. B | 78. B | 98. B
19. B | 39. B | 59. B | 79. B | 99. D
20. B | 40. A | 60. C | 80. C | 100. B

---

## **Study Tips:**
1. Focus on the differences between similar concepts (e.g., pass-by-value vs pass-by-reference)
2. Understand when to use each STL container
3. Know the syntax for operator overloading (especially prefix vs postfix)
4. Remember access specifiers and their scope
5. Practice identifying correct syntax patterns
6. Understand the purpose of each concept, not just memorization

**Good luck on your exam!**
