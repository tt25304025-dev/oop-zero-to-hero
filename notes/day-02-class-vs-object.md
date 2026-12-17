# Day 2: Class vs Object

A **class** is a blueprint. It describes what attributes and methods its objects will have, but it is not a real thing by itself.

An **object** is an instance of a class — a real thing created from the blueprint, with its own values.

## Attributes vs methods

- **Attributes** are the data an object holds, such as a student's `name` and `age`.
- **Methods** are the actions an object can perform, such as `introduce()`.

## Small Java example

```java
class Student {
    String name;

    void introduce() {
        System.out.println("Hi, I am " + name + ".");
    }
}

public class Main {
    public static void main(String[] args) {
        Student first = new Student();
        first.name = "Thushan";

        Student second = new Student();
        second.name = "Nimal";

        first.introduce();
        second.introduce();
    }
}
```

One `Student` class created two separate objects, `first` and `second`, each with its own `name`.
