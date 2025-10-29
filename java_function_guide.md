# How to Make Functions in Java

## Basic Function Syntax

In Java, functions are called **methods**. Here's the basic structure:

```java
accessModifier returnType methodName(parameters) {
    // method body
    return value; // if returnType is not void
}
```

## Examples

### 1. Simple Method with No Parameters
```java
public class Example {
    public void sayHello() {
        System.out.println("Hello, World!");
    }
}
```

### 2. Method with Parameters
```java
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}
```

### 3. Method with Return Value
```java
public class MathUtils {
    public double square(double number) {
        return number * number;
    }
}
```

### 4. Static Method (Can be called without creating an object)
```java
public class Utility {
    public static int multiply(int x, int y) {
        return x * y;
    }
    
    // Usage: Utility.multiply(5, 3);
}
```

### 5. Method with Multiple Parameters and Different Types
```java
public class Person {
    public String greet(String name, int age) {
        return "Hello " + name + ", you are " + age + " years old.";
    }
}
```

### 6. Void Method (No Return Value)
```java
public class Printer {
    public void printMessage(String message) {
        System.out.println(message);
    }
}
```

## Access Modifiers

- **public**: Accessible from anywhere
- **private**: Only accessible within the same class
- **protected**: Accessible within the same package and subclasses
- **default** (no modifier): Accessible within the same package

## Complete Example

```java
public class Calculator {
    // Instance method
    public int add(int a, int b) {
        return a + b;
    }
    
    // Static method
    public static int subtract(int a, int b) {
        return a - b;
    }
    
    // Private method
    private double divide(double a, double b) {
        if (b != 0) {
            return a / b;
        }
        return 0;
    }
    
    // Main method (entry point)
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        
        // Calling instance method
        int sum = calc.add(10, 5);
        System.out.println("Sum: " + sum);
        
        // Calling static method
        int difference = Calculator.subtract(10, 5);
        System.out.println("Difference: " + difference);
    }
}
```

## Key Points

1. Every method must be inside a class
2. Use `void` if the method doesn't return anything
3. Static methods belong to the class, not instances
4. Method names should use camelCase convention
5. The `main` method is the entry point: `public static void main(String[] args)`
