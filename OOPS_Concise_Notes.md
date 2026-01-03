# OOP Interview Questions - Concise Guide

## Question 01: Why do we need OOP?

**Definition:** OOP organizes code around objects (data + methods) instead of just functions.

**Explanation:** Traditional procedural programming becomes messy as programs grow because data and functions are separate, leading to uncontrolled access and modifications. OOP solves this by bundling related data and functions together into objects, making code more organized, secure, and easier to maintain. Think of it like organizing files into folders rather than dumping everything in one place - each object encapsulates its own data and behavior, reducing complexity and preventing unwanted interference.

**Benefits:**

- **Modularity** - Break problems into smaller objects
- **Reusability** - Write once, use many times
- **Maintainability** - Fix bugs in one place
- **Security** - Control data access
- **Real-world modeling** - Code mirrors reality

```cpp
// Without OOP
double balance;
void withdraw(double amt) { /* unprotected */ }

// With OOP
class Account {
private:
    double balance;  // Protected
public:
    void withdraw(double amt) { if(amt <= balance) balance -= amt; }
};
```

---

## Question 02: What are the 4 pillars of OOP?

**Explanation:** The four pillars are fundamental principles that make OOP powerful. Encapsulation wraps data with protective methods (like a capsule protecting medicine). Abstraction hides unnecessary details (like driving a car without knowing engine internals). Inheritance allows code reuse by creating specialized versions (like a child inheriting traits from parents). Polymorphism enables treating different objects uniformly through a common interface (like different animals responding to "speak" differently). Together, these create flexible, maintainable, and scalable software.

### 1. **Encapsulation** - Bundle data & methods, hide internals

```cpp
class Account {
private: double balance;  // Hidden
public: void deposit(double amt) 
{ balance += amt; }  // Controlled
};
```

### 2. **Abstraction** - Hide complexity, show only essentials

```cpp
class EmailService {
public: void send(string to, string msg) { /* complex stuff hidden */ }
};
```

### 3. **Inheritance** - Child class inherits from parent

```cpp
class Animal { public: void eat() {} };
class Dog : public Animal { public: void bark() {} };  // Inherits eat()
```

### 4. **Polymorphism** - Same interface, different behaviors

```cpp
class Animal { public: virtual void speak() = 0; };
class Dog : public Animal { void speak() override { cout << "Woof!"; } };
class Cat : public Animal { void speak() override { cout << "Meow!"; } };
```

---

## Question 03: What is Class and Object?

**Explanation:** A class is a template that defines what properties (data) and behaviors (methods) something should have, but it doesn't occupy memory until you create an object from it. An object is an actual instance created from the class blueprint, living in memory with its own unique data. For example, "Car" class defines that all cars have brand and speed, but "car1" and "car2" are actual car objects with specific brands (Toyota, Honda) stored in separate memory locations.

- **Class** = Blueprint (defines structure)
- **Object** = Instance (actual entity in memory)

```cpp
class Car {  // Blueprint
    string brand;
    int speed;
public:
    Car(string b) : brand(b), speed(0) {}
    void accelerate() { speed += 10; }
};

Car car1("Toyota");  // Object 1
Car car2("Honda");   // Object 2 - separate memory
```

---

## Question 04: Abstraction VS Encapsulation?

**Explanation:** These are often confused but serve different purposes. Encapsulation is about _security and access control_ - deciding which parts of your code should be private vs public, protecting data from unauthorized access. Abstraction is about _simplicity and hiding complexity_ - showing only relevant features and hiding implementation details to reduce cognitive load. Encapsulation asks "Who should access this?", while abstraction asks "What should users see?". Both use similar mechanisms (private/public) but have different goals.

**Encapsulation** - Focus: WHO can access WHAT (data protection)

```cpp
class Account {
private: double balance;  // Hide data
public: void withdraw(double amt);  // Control access
};
```

**Abstraction** - Focus: WHAT to show, HOW to hide (complexity hiding)

```cpp
class Payment {
public: void process() { /* simple interface */ }
private: void validate(), encrypt(), transmit();  // Hidden complexity
};
```

**Key Difference:**

- Encapsulation = Protecting data (access control)
- Abstraction = Simplifying interface (hide implementation)

---

## Question 05: Explain Inheritance

**Definition:** Child class acquires properties from parent class.

**Explanation:** Inheritance promotes code reusability by allowing new classes to be built upon existing ones. The child (derived) class automatically gets all non-private members from the parent (base) class, and can add its own unique features or override parent behaviors. This creates an "IS-A" relationship - a Dog IS-AN Animal, so it inherits eating behavior but adds its own barking. It prevents code duplication and creates logical hierarchies that mirror real-world relationships.

**Types:**

1. Single: `Parent → Child`
2. Multilevel: `Grandparent → Parent → Child`
3. Hierarchical: `Parent → Child1, Child2, Child3`
4. Multiple: `Parent1, Parent2 → Child` (C++)

```cpp
class Animal {  // Parent
protected:
    string name;
public:
    Animal(string n) : name(n) {}
    void eat() { cout << name << " eating" << endl; }
};

class Dog : public Animal {  // Child
public:
    Dog(string n) : Animal(n) {}
    void bark() { cout << name << " barking" << endl; }
};

Dog d("Buddy");
d.eat();   // Inherited
d.bark();  // Own method
```

---

## Question 06-07: Virtual Keyword and Overriding?

**Virtual** - Enables runtime polymorphism (dynamic binding)
The virtual keyword tells the compiler: "Don't decide which function to call right now. Wait until the program runs and check what type of object it actually is."
With virtual, the program checks at runtime what object it really is and calls the correct method!


**Overriding** - Child redefines parent's virtual method
Overriding is when a child class provides its own version of a method that already exists in the parent class. The child says: "I know you have this method, but I want to do it MY way."
Parent method MUST be virtual
Why Do We Need Overriding?
1. Specialization:
The parent provides a general behavior, but each child needs its own specific version.

2. Same Interface, Different Behavior:
All animals have makeSound(), but each sounds different. Same method name, different implementation.

3. Polymorphism:
You can treat all children as parent type, but each executes its own version.

**Explanation:** Without "virtual", the compiler decides which method to call based on the pointer type at compile time (static binding). With "virtual", the decision is made at runtime based on the actual object type (dynamic binding). This enables true polymorphism - you can have a parent pointer pointing to different child objects, and each will execute its own version of the method. Overriding is when the child provides a specialized implementation of the parent's virtual method, customizing behavior while maintaining the same interface.

```cpp
class Animal {
public:
    virtual void sound() { cout << "Some sound"; }  // Virtual
};

class Dog : public Animal {
public:
    void sound() override { cout << "Woof!"; }  // Override
};

Animal* a = new Dog();
a->sound();  // Output: "Woof!" (calls Dog's version at runtime)
```

**Without virtual:**

```cpp
class Animal {
public:
    void sound() { cout << "Some sound"; }  // Non-virtual
};
Animal* a = new Dog();
a->sound();  // Output: "Some sound" ✗ (calls Animal's version)
```

---

## Question 08: Explain Overloading

**Definition:** Multiple methods with same name but different parameters. Resolved at compile time.

**Explanation:** Overloading provides convenience by allowing the same method name to handle different types or numbers of parameters. The compiler automatically selects the appropriate version based on the arguments you pass. This makes code more intuitive - instead of having add_int(), add_double(), add_three_ints(), you just have multiple add() methods. It's resolved at compile time (static polymorphism), so there's no runtime overhead. Common examples include constructors with different parameter lists and operators like + working with different types.

```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }              // 2 ints
    double add(double a, double b) { return a + b; }     // 2 doubles
    int add(int a, int b, int c) { return a + b + c; }   // 3 ints
};

Calculator c;
c.add(5, 3);        // Calls add(int, int)
c.add(5.5, 3.2);    // Calls add(double, double)
c.add(1, 2, 3);     // Calls add(int, int, int)
```

---

## Question 09: Overloading VS Overriding?

**Explanation:** These are two completely different concepts often confused due to similar names. Overloading is about having multiple methods with the same name but different signatures in the same class (compile-time), providing convenience. Overriding is about a child class replacing a parent's method with the same signature (runtime), providing specialization. Overloading = same name, different parameters, same/different class. Overriding = same name, same parameters, parent-child relationship. One is for convenience, the other for polymorphism.

| Aspect         | Overloading               | Overriding                              |
| -------------- | ------------------------- | --------------------------------------- |
| **When**       | Compile time              | Runtime                                 |
| **Where**      | Same class                | Parent-child                            |
| **Parameters** | Different                 | Same                                    |
| **Virtual**    | Not needed                | Required                                |
| **Example**    | `add(int)`, `add(double)` | Parent's `speak()` vs Child's `speak()` |

```cpp
// OVERLOADING - Compile time
class Printer {
    void print(int x) {}
    void print(string s) {}  // Different params
};

// OVERRIDING - Runtime
class Animal {
    virtual void speak() {}
};
class Dog : public Animal {
    void speak() override {}  // Same signature
};
```

---

## Question 10: What is Polymorphism?

**Definition:** "Many forms" - same interface, different implementations.

Polymorphism means "many forms." It's the ability of different objects to respond to the same message (method call) in their own way

**Explanation:** Polymorphism is the ability to treat different types of objects through a common interface while each behaves according to its actual type. It's like a universal remote that works with different devices - same buttons (interface), but TV responds with channel changes while AC responds with temperature changes. Compile-time polymorphism (overloading, templates) is resolved by compiler and is fast. Runtime polymorphism (virtual functions) is resolved during execution, providing flexibility to work with objects whose exact types aren't known until runtime.

**Types:**

1. **Compile-time** (Static) - Overloading, templates
2. **Runtime** (Dynamic) - Virtual functions, overriding

```cpp
// Runtime Polymorphism Example
class Shape {
public:
    virtual void draw() = 0;
    virtual double area() = 0;
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    void draw() override { cout << "Drawing Circle" << endl; }
    double area() override { return 3.14 * radius * radius; }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double width, double height) : w(width), h(height) {}
    void draw() override { cout << "Drawing Rectangle" << endl; }
    double area() override { return w * h; }
};

// Polymorphism in action
Shape* shapes[2];
shapes[0] = new Circle(5);
shapes[1] = new Rectangle(4, 6);

for(int i = 0; i < 2; i++) {
    shapes[i]->draw();  // Different behavior based on actual object
    cout << "Area: " << shapes[i]->area() << endl;
}
```

---

## Question 11: Can Polymorphism work without Inheritance?

**Answer:** Yes, for compile-time polymorphism (overloading, templates). No for runtime polymorphism.

**Explanation:** Compile-time polymorphism doesn't require inheritance at all - function overloading and templates work within a single class or as standalone functions. However, runtime polymorphism fundamentally requires inheritance because it's based on virtual functions and the IS-A relationship between parent and child classes. The virtual table (vtable) mechanism that enables runtime method resolution only makes sense in an inheritance hierarchy where child classes override parent methods.

```cpp
// Without Inheritance - Function Overloading
class Printer {
public:
    void print(int x) { cout << x; }
    void print(string s) { cout << s; }  // Polymorphism without inheritance
};

// Without Inheritance - Templates
template<typename T>
void display(T value) { cout << value; }

display(10);      // Works with int
display("Hi");    // Works with string
```

---

## Question 12: Static VS Dynamic Polymorphism?

**Explanation:** Static (compile-time) polymorphism is resolved by the compiler during compilation - it's fast because it's just a direct function call, but you lose flexibility since everything is decided beforehand. Dynamic (runtime) polymorphism is resolved during program execution using virtual function tables - it's slightly slower due to an extra pointer lookup, but provides tremendous flexibility to handle objects whose types aren't known until runtime. Use static for performance-critical code with known types, use dynamic for flexible designs with inheritance hierarchies.

**Static (Compile-time):**

- Function overloading, operator overloading, templates
- Fast (direct call)
- No flexibility at runtime

**Dynamic (Runtime):**

- Virtual functions, overriding
- Flexible (runtime decision)
- Slight overhead (vtable lookup)

```cpp
// STATIC
class Math {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
};
// Compiler decides which add() at compile time

// DYNAMIC
class Animal {
    virtual void sound() = 0;
};
class Dog : public Animal {
    void sound() override { cout << "Woof"; }
};
Animal* a = new Dog();
a->sound();  // Decision at runtime based on actual object
```

---

## Question 13: Explain Operator Overloading

**Definition:** Give custom meaning to operators for user-defined types.

**Explanation:** Operator overloading lets you use familiar operators (+, -, \*, ==, etc.) with your own classes, making code more intuitive and readable. Instead of writing c3 = c1.add(c2) for complex numbers, you can write c3 = c1 + c2, which is more natural. It's syntactic sugar that doesn't add functionality but improves code readability by making user-defined types behave like built-in types. You're teaching the compiler what + or << means for your custom class, just like it knows what + means for integers.

```cpp
class Complex {
    double real, imag;
public:
    Complex(double r, double i) : real(r), imag(i) {}

    // Overload + operator
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    // Overload << operator (friend function)
    friend ostream& operator<<(ostream& out, const Complex& c) {
        out << c.real << " + " << c.imag << "i";
        return out;
    }
};

Complex c1(3, 4);
Complex c2(1, 2);
Complex c3 = c1 + c2;  // Using overloaded +
cout << c3;            // Using overloaded <<
```

---

## Question 14: How to do Custom Operator Overloading?

**Syntax:** `ReturnType operator Symbol(Parameters) { }`

**Explanation:** Operator overloading is done by defining special member functions with the keyword "operator" followed by the operator symbol. For binary operators (like +, ==), you define how your class interacts with another instance. For unary operators (like ++, --), you handle prefix (++x) and postfix (x++) versions differently - postfix uses a dummy int parameter. Some operators like << and >> are typically overloaded as friend functions because the left operand is not your class (it's ostream/istream).

```cpp
class Point {
    int x, y;
public:
    Point(int a, int b) : x(a), y(b) {}

    // Overload +
    Point operator+(const Point& p) {
        return Point(x + p.x, y + p.y);
    }

    // Overload ==
    bool operator==(const Point& p) {
        return (x == p.x && y == p.y);
    }

    // Overload ++ (prefix)
    Point& operator++() {
        ++x; ++y;
        return *this;
    }

    // Overload ++ (postfix)
    Point operator++(int) {  // Dummy int parameter
        Point temp = *this;
        x++; y++;
        return temp;
    }
};
```

---

## Question 15: Why do we need Abstract Classes?

**Definition:** Class with at least one pure virtual function. Cannot be instantiated. Forces child classes to implement methods.

**Explanation:** Abstract classes serve as contracts or templates that enforce a common interface across multiple child classes. You can't create objects of an abstract class because it's incomplete by design - it defines what methods must exist but doesn't implement them all. This forces every concrete child class to provide their own implementations, ensuring consistency across different implementations. It's like defining "every vehicle must have start() and stop() methods" without specifying how - cars, bikes, and boats all implement these differently but the interface remains consistent.

```cpp
// Abstract class
class Shape {
public:
    virtual void draw() = 0;  // Pure virtual = abstract
    virtual double area() = 0;
    virtual ~Shape() {}
};

// Concrete class
class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    void draw() override { cout << "Circle"; }
    double area() override { return 3.14 * radius * radius; }
};

// Shape s;  // ERROR: Can't instantiate abstract class
Shape* s = new Circle(5);  // OK: Pointer to abstract, object is concrete
```

**Why needed:**

- Define interface/contract
- Force implementation in children
- Prevent instantiation of incomplete classes

---

## Question 16: Are Abstract methods Virtual?

**Answer:** Yes, abstract methods (pure virtual functions) are always virtual.

**Explanation:** In C++, to make a method abstract (force child classes to implement it), you must declare it as virtual and assign it to 0 (pure virtual). The virtual keyword is mandatory because abstraction relies on runtime polymorphism - the program must know to call the child's implementation at runtime. Without virtual, there's no dynamic dispatch, and the concept of abstract methods wouldn't work. Other languages like Java automatically make abstract methods virtual, but C++ requires explicit virtual keyword.

```cpp
class Base {
public:
    virtual void method() = 0;  // Pure virtual = abstract = virtual
};
```

In C++, you MUST use `virtual` keyword for pure virtual functions.

---

## Question 17-18: Can we create instance of Abstract Class? Must we implement abstract methods?

**Q17:** No, cannot instantiate abstract class.

```cpp
class Abstract { virtual void func() = 0; };
// Abstract a;  // ERROR
Abstract* ptr = new Concrete();  // OK (pointer to abstract, object is concrete)
```

**Q18:** Yes, must implement ALL pure virtual methods to create objects.

```cpp
class Base {
    virtual void method1() = 0;
    virtual void method2() = 0;
};

class Partial : public Base {
    void method1() override {}  // Only implemented one
    // method2() not implemented
};
// Partial p;  // ERROR: Still abstract

class Complete : public Base {
    void method1() override {}
    void method2() override {}  // Both implemented
};
Complete c;  // OK
```

---

## Question 19: Why can't simple base class replace Abstract Classes?

**Answer:** Abstract classes ENFORCE implementation. Regular base class doesn't.

**Explanation:** A regular base class with virtual methods provides default implementations, making overriding optional. This is dangerous because developers might forget to override critical methods, leading to incorrect behavior with no compile-time errors. Abstract classes force compilation errors if child classes don't implement required methods, catching mistakes early. It's the difference between a suggestion (regular base) and a contract (abstract base) - abstract classes provide compile-time safety by making implementation mandatory, not optional.

```cpp
// Regular base - Optional override (RISKY)
class Payment {
public:
    virtual void process() { cout << "Default"; }  // Has implementation
};

class CreditCard : public Payment {
    // Forgot to override - no error! Uses default (WRONG)
};

// Abstract base - Mandatory override (SAFE)
class Payment {
public:
    virtual void process() = 0;  // No implementation
};

class CreditCard : public Payment {
    // Must override or compiler error
    void process() override { cout << "CC Payment"; }
};
```

---

## Question 20: Explain Interface and Why needed?

**Definition:** Pure abstract class (all methods are pure virtual). Like a contract - defines WHAT, not HOW.

**Explanation:** Interfaces define pure contracts with zero implementation - they specify capabilities without dictating how to achieve them. This enables loose coupling because code depends on abstractions (interfaces) rather than concrete implementations, making systems more flexible and testable. Interfaces allow multiple inheritance safely (no diamond problem since there's no data/implementation to conflict). They're essential for dependency injection, mocking in tests, and plugin architectures where you want to swap implementations without changing client code.

```cpp
// Interface (C++ style)
class IDrawable {
public:
    virtual void draw() = 0;
    virtual ~IDrawable() {}
};

class IClickable {
public:
    virtual void onClick() = 0;
    virtual ~IClickable() {}
};

// Class implementing multiple interfaces
class Button : public IDrawable, public IClickable {
public:
    void draw() override { cout << "Drawing button"; }
    void onClick() override { cout << "Button clicked"; }
};
```

**Why needed:**

- Define contract
- Multiple inheritance of interfaces (safe)
- Loose coupling
- Easy to mock for testing

---

## Question 21-22: Can we write logic in Interface? Can we define private methods?

**Q21:** In C++, yes (but defeats purpose). In Java 8+, yes (default methods).

**Explanation (Q21 & Q22):** Technically, C++ allows concrete methods in interface-like classes, but this violates the pure interface concept. True interfaces should only declare capabilities, not implement them - adding logic makes them abstract classes instead. Private methods in interfaces are generally not supported in C++ (methods should be public contracts), though Java 9+ allows private helper methods to avoid code duplication in default methods. The core principle is that interfaces should define "what" without "how", keeping them lightweight and focused on contracts.

```cpp
class ILogger {
public:
    virtual void log(string msg) = 0;  // Pure virtual

    // Can have concrete methods (not ideal for pure interface)
    void logWithTime(string msg) {
        cout << "[" << getTime() << "] " << msg;
    }
};
```

**Q22:** No in C++ (interface methods should be public). Yes in Java 9+ (private helpers).

**Best Practice:** Keep interfaces pure - only public abstract methods.

---

## Question 23: Best practice to change Interface?

**Explanation:** Changing interfaces is risky because existing implementations depend on them - adding a new method breaks all existing code. Solution 1: Create a new interface that extends the old one, preserving backward compatibility. Solution 2: Add methods with default implementations (though this somewhat violates pure interface concept). Solution 3: Follow Interface Segregation Principle from the start - use multiple small interfaces instead of one large one, making future changes easier. The key is never modifying existing interface methods, only extending with new optional capabilities.

**Solution 1:** Create new interface (extend old one)

```cpp
class IPayment { virtual void pay() = 0; };
class IPaymentV2 : public IPayment { virtual void refund() = 0; };  // Extend
```

**Solution 2:** Add method with default implementation

```cpp
class IPayment {
    virtual void pay() = 0;
    virtual void refund() { /* default */ }  // Won't break existing code
};
```

**Solution 3:** Create separate interface (Interface Segregation)

```cpp
class IPayment { virtual void pay() = 0; };
class IRefundable { virtual void refund() = 0; };  // Separate interface
```

---

## Question 24: Multiple Inheritance in Interfaces?

**Answer:** Yes, it's safe! No diamond problem because interfaces have no data.

**Explanation:** Multiple inheritance is dangerous with classes because of the diamond problem - if two parent classes have the same data member or method implementation, the compiler doesn't know which one to use. However, interfaces have no data members and no implementations (pure virtual methods), so there's nothing to conflict! A class can safely implement multiple interfaces because it's just promising to provide implementations for multiple contracts. This is why languages like Java prohibit multiple class inheritance but allow multiple interface implementation.

```cpp
class IDrawable { virtual void draw() = 0; };
class IClickable { virtual void onClick() = 0; };
class IResizable { virtual void resize() = 0; };

// Multiple interface inheritance
class Button : public IDrawable, public IClickable, public IResizable {
public:
    void draw() override {}
    void onClick() override {}
    void resize() override {}
};

Button btn;
IDrawable* d = &btn;  // Can treat as IDrawable
IClickable* c = &btn;  // Can treat as IClickable
```

---

## Question 25: Interface Segregation Principle (ISP)?

**Definition:** "Don't force clients to depend on interfaces they don't use." Many small interfaces > one large interface.

**Explanation:** ISP advocates creating focused, role-specific interfaces instead of bloated, general-purpose ones. When interfaces are too large, implementing classes are forced to provide dummy implementations for methods they don't need, leading to brittle code and confusing contracts. Small, cohesive interfaces make systems more flexible - clients only depend on what they actually use, and changes to unused methods don't affect them. It's about separating concerns at the interface level, making code more maintainable and reducing coupling between unrelated functionalities.

```cpp
// WRONG - Fat interface
class IWorker {
    virtual void work() = 0;
    virtual void eat() = 0;  // Robot doesn't eat!
};

class Robot : public IWorker {
    void work() override {}
    void eat() override { throw "Robots don't eat!"; }  // Forced to implement
};

// RIGHT - Segregated interfaces
class IWorkable { virtual void work() = 0; };
class IFeedable { virtual void eat() = 0; };

class Human : public IWorkable, public IFeedable {
    void work() override {}
    void eat() override {}
};

class Robot : public IWorkable {  // Only implements what it needs
    void work() override {}
};
```

---

## Question 26: Can we create instance of Interface?

**Answer:** No. Interfaces are abstract.

**Explanation:** Interfaces consist entirely of pure virtual functions with no implementations. Creating an instance would mean having an object with callable methods that have no code to execute, which is impossible and meaningless. You can only create pointers or references to interfaces that actually point to concrete objects implementing those interfaces. This enforces the contract pattern - interfaces define what must be done, but concrete classes provide the actual implementation that can be instantiated.

```cpp
class IPayment { virtual void pay() = 0; };

// IPayment p;  // ERROR
// IPayment* p = new IPayment();  // ERROR

IPayment* p = new CreditCard();  // OK (pointer to interface, object is concrete)
```

---

## Question 27: Can we do multiple inheritance of Interfaces?

**Answer:** Yes! It's safe because interfaces have no data (no diamond problem).

**Explanation:** Multiple interface inheritance is not only allowed but encouraged because it enables a class to fulfill multiple contracts simultaneously without the conflicts that plague multiple class inheritance. Since interfaces contain only pure virtual functions (no data, no implementation), there's no ambiguity about which member to inherit - the implementing class provides all the implementations. This allows powerful compositional designs where objects can be treated polymorphically through any of their implemented interface types, enabling flexible and decoupled architectures.

```cpp
class IDrawable { virtual void draw() = 0; };
class IMovable { virtual void move() = 0; };
class IClickable { virtual void onClick() = 0; };

// Multiple interface inheritance
class Button : public IDrawable, public IMovable, public IClickable {
public:
    void draw() override { cout << "Drawing"; }
    void move() override { cout << "Moving"; }
    void onClick() override { cout << "Clicked"; }
};
```

**Why Safe:**

- Interfaces have no data members
- No ambiguity about which data to inherit
- Only method contracts, no implementation conflicts

---

## Summary

### Core Concepts:

1. **Encapsulation** - Hide data, control access
2. **Abstraction** - Hide complexity, show essentials
3. **Inheritance** - Reuse code (parent → child)
4. **Polymorphism** - Same interface, different implementations

### Key Distinctions:

- **Overloading** (compile time) vs **Overriding** (runtime)
- **Static polymorphism** (fast, fixed) vs **Dynamic polymorphism** (flexible)
- **Abstract class** (partial implementation) vs **Interface** (no implementation)
- **Class** (blueprint) vs **Object** (instance)

### Best Practices:

- Use virtual for runtime polymorphism
- Prefer interfaces for contracts
- Follow Interface Segregation Principle
- Abstract classes for common behavior + enforcement
- Overloading for convenience, overriding for specialization

---

---

## SOLID Principles

### What are SOLID Principles?

**Definition:** SOLID is an acronym for 5 design principles that make object-oriented software more maintainable, flexible, and scalable.

**Simple Explanation:** These are rules discovered by experienced programmers that help you write better code. Following SOLID makes your code easier to understand, test, change, and extend. Think of them as best practices for organizing your classes and their relationships.

---

## S - Single Responsibility Principle (SRP)

**Definition:** A class should have only ONE reason to change. Each class should do ONE thing only.

**Explanation:** Don't create "god classes" that do everything. When a class handles multiple responsibilities, changes in one area can accidentally break other areas. It's harder to understand, test, and maintain. Instead, split responsibilities into separate classes - one for data, one for database operations, one for business logic, etc. This makes each class focused, simple, and easy to modify independently without affecting others.

**Example:**
```cpp
// ❌ BAD - Multiple responsibilities
class Employee {
    void calculateSalary() { }  // Responsibility 1
    void saveToDatabase() { }   // Responsibility 2
    void generateReport() { }   // Responsibility 3
    // Too many reasons to change!
};

// ✅ GOOD - Single responsibility
class Employee {
    void calculateSalary() { }  // Only handles employee data
};
class EmployeeDB {
    void save(Employee& e) { }  // Only handles database
};
class EmployeeReport {
    void generate(Employee& e) { }  // Only handles reports
};
```

---

## O - Open/Closed Principle (OCP)

**Definition:** Classes should be OPEN for extension but CLOSED for modification.

**Explanation:** You should be able to add new features without changing existing code. When you need new functionality, extend by creating new classes (inheritance/interfaces) rather than modifying old code. This reduces the risk of breaking working code and makes the system more stable. It's like adding new apps to your phone without modifying the phone's operating system - the OS is closed for modification but open for extension through apps.

**Example:**
```cpp
// ❌ BAD - Must modify existing code for new features
class Payment {
    void process(string type) {
        if(type == "credit") { /* ... */ }
        else if(type == "paypal") { /* ... */ }
        // Adding new type requires modifying this class
    }
};

// ✅ GOOD - Add new types without modifying existing code
class Payment {
    virtual void process() = 0;
};
class CreditCard : public Payment {
    void process() override { /* ... */ }
};
class PayPal : public Payment {
    void process() override { /* ... */ }
};
// Add GooglePay? Just create new class, don't touch existing ones!
```

---

## L - Liskov Substitution Principle (LSP)

**Definition:** Child classes should be replaceable with parent class without breaking the program.

**Explanation:** If you have a function that works with a parent class, it should work equally well with any child class without modifications or unexpected behavior. The child shouldn't violate the parent's contract or throw exceptions where the parent doesn't. This ensures inheritance is used correctly and prevents subtle bugs. For example, if code expects all Birds to fly(), having a Penguin class that throws an error violates LSP - better to have separate FlyingBird and NonFlyingBird hierarchies.

**Example:**
```cpp
// ❌ BAD - Penguin violates parent's contract
class Bird {
    virtual void fly() { }
};
class Penguin : public Bird {
    void fly() override { throw "Can't fly!"; }  // Breaks LSP
};

// ✅ GOOD - Proper hierarchy
class Bird { };
class FlyingBird : public Bird {
    virtual void fly() { }
};
class Sparrow : public FlyingBird {
    void fly() override { }  // Safe
};
class Penguin : public Bird {
    void swim() { }  // Penguin-specific behavior
};
```

---

## I - Interface Segregation Principle (ISP)

**Definition:** Don't force classes to implement interfaces they don't use. Many small, specific interfaces are better than one large interface.

**Explanation:** Creating large interfaces with many methods forces implementing classes to provide dummy implementations for methods they don't need. This leads to bloated, confusing code with unused methods. Instead, create small, focused interfaces where each defines a specific capability. A class then implements only the interfaces it needs. It's like ordering from a menu - you should only order what you want, not be forced to buy an entire combo you won't use.

**Example:**
```cpp
// ❌ BAD - Fat interface
class IWorker {
    virtual void work() = 0;
    virtual void eat() = 0;   // Not all workers eat
    virtual void sleep() = 0; // Not all workers sleep
};
class Robot : public IWorker {
    void work() override { }
    void eat() override { throw "Robots don't eat"; }  // Forced dummy
    void sleep() override { throw "Robots don't sleep"; }
};

// ✅ GOOD - Small, focused interfaces
class IWorkable { virtual void work() = 0; };
class IFeedable { virtual void eat() = 0; };
class ISleepable { virtual void sleep() = 0; };

class Human : public IWorkable, public IFeedable, public ISleepable {
    void work() override { }
    void eat() override { }
    void sleep() override { }
};
class Robot : public IWorkable {
    void work() override { }  // Only implements what it needs
};
```

---

## D - Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces).

**Explanation:** Your main business logic shouldn't depend directly on specific implementations like MySQL or a particular API. Instead, both should depend on interfaces/contracts. This creates loose coupling - you can easily swap implementations (MySQL to MongoDB) without changing business logic. It makes code flexible, testable (use fake implementations in tests), and maintainable. The "inversion" means instead of high-level depending on low-level, both depend on the abstraction in the middle.

**Example:**
```cpp
// ❌ BAD - UserService depends on concrete MySQL class
class MySQLDB { void save() { } };
class UserService {
    MySQLDB db;  // Tightly coupled
    void registerUser() { db.save(); }
};
// Hard to switch database or test

// ✅ GOOD - Both depend on interface
class IDatabase {
    virtual void save() = 0;
};
class MySQLDB : public IDatabase {
    void save() override { }
};
class MongoDB : public IDatabase {
    void save() override { }
};
class UserService {
    IDatabase* db;  // Depends on abstraction
    UserService(IDatabase* database) : db(database) { }
    void registerUser() { db->save(); }
};
// Easy to switch: just pass different implementation
```

---

## SOLID Principles - Quick Summary

| Principle | Simple Rule | Benefit |
|-----------|-------------|---------|
| **S**ingle Responsibility | One class = One job | Easy to understand & modify |
| **O**pen/Closed | Add features without changing code | Stable & extensible |
| **L**iskov Substitution | Child can replace parent safely | Reliable inheritance |
| **I**nterface Segregation | Small focused interfaces | No forced dummy methods |
| **D**ependency Inversion | Depend on interfaces not concrete classes | Flexible & testable |

**Why Follow SOLID?**
- ✅ Easier to understand and maintain
- ✅ Easier to test in isolation
- ✅ Easier to extend with new features
- ✅ Less likely to break existing code
- ✅ More flexible and reusable

**Remember:** SOLID principles are guidelines, not strict rules. Use them to make better design decisions, but don't over-engineer simple code. Apply them when they provide clear benefits for your specific situation.

---