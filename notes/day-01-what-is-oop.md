# Day 1: What is OOP?

Object-oriented programming (OOP) is a way of organizing code around **objects** — things that combine data (attributes) with actions (methods).

**Class vs object in one line:** a class is the blueprint, and an object is a real instance made from that blueprint.

## The four pillars

- **Encapsulation:** keep data inside an object and control access to it.
- **Inheritance:** let a new class reuse and extend an existing class.
- **Polymorphism:** let different objects respond to the same method call in their own way.
- **Abstraction:** show only the essential features and hide the complex details.

## Tiny Java example

```java
class Car {
    String color;

    void drive() {
        System.out.println("The " + color + " car is driving.");
    }
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Car();
        myCar.color = "red";
        myCar.drive();
    }
}
```

Here, `Car` is the class and `myCar` is an object created from it.
