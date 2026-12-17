# Day 4: Inheritance

Inheritance lets one class reuse and extend another class. If a `Dog` **is an** `Animal`, then `Dog` can inherit the common fields and methods of `Animal` and add its own.

## The idea

- Use `extends` to inherit: `class Dog extends Animal`.
- The child class (subclass) gets the parent's (superclass) non-private fields and methods for free.
- Use `super(...)` in the child constructor to call the parent constructor. It must be the first line.
- The child can add new methods, or override a parent method to change its behaviour (more on that in Day 5).

## Example: Animal and Dog

```java
class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void makeSound() {
        System.out.println(name + " makes a sound.");
    }
}

class Dog extends Animal {
    public Dog(String name) {
        super(name); // call the Animal constructor
    }

    @Override
    public void makeSound() {
        System.out.println(name + " barks: Woof!");
    }

    public void fetch() {
        System.out.println(name + " fetches the ball.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog("Pochi");
        dog.eat();       // inherited from Animal
        dog.makeSound(); // Dog's own version
        dog.fetch();     // only Dog has this
    }
}
```

## The is-a test

Before using inheritance, say the sentence out loud: "A Dog **is an** Animal." That is true, so inheritance fits. "A Car **is an** Engine" is false — a car **has an** engine. That is composition, not inheritance.

## When NOT to use inheritance

Inheritance tightly couples the child to the parent: change the parent and every child can break. Prefer **composition** (a class holding another object as a field) when the relationship is "has-a", or when you only want to reuse a little code. A good rule: inherit for a real is-a relationship, compose for everything else.

## Mini exercise

Create a `Vehicle` class with a `brand` field and a `start()` method. Then create `Car extends Vehicle` that overrides `start()` to print a car-specific message. Call both methods from `main` and compare the output.

**Key takeaway:** use `extends` for a true is-a relationship, call `super(...)` first in the constructor, and prefer composition when it is really has-a.
