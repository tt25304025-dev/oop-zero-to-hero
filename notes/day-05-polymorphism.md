# Day 5: Polymorphism

Polymorphism means "many forms": one method call can behave differently depending on the actual object it runs on. You write code against a general type (like `Shape`), and each subclass supplies its own version of the behaviour.

## Overriding vs overloading

These two get mixed up constantly, so keep them apart:

- **Overriding** — a subclass replaces a parent method with the *same* name and *same* parameters. It happens at **runtime** (dynamic dispatch). Mark it with `@Override`.
- **Overloading** — the same class has several methods with the same name but *different* parameters, e.g. `print(int)` and `print(String)`. Java picks one at **compile time**.

## Example: Shape, Circle, Rectangle

```java
import java.util.List;

abstract class Shape {
    public abstract double area();

    public String describe() {
        return getClass().getSimpleName() + " with area " + area();
    }
}

class Circle extends Shape {
    private final double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private final double width;
    private final double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Shape> shapes = List.of(new Circle(2), new Rectangle(3, 4));
        for (Shape shape : shapes) {
            // Same call, different behaviour per object:
            System.out.println(shape.describe());
        }
    }
}
```

## Dynamic dispatch

The variable type is `Shape`, but Java looks at the **actual object** at runtime. When `shape.area()` runs, Java calls `Circle.area()` for a circle and `Rectangle.area()` for a rectangle. That runtime choice is called dynamic dispatch — and it is why adding a new shape later needs no changes to the loop above.

## Why it matters

- You can treat different objects through one common type (a `List<Shape>`).
- New types plug in without rewriting existing code.
- Code reads at the level of the idea ("every shape has an area"), not the details.

## Mini exercise

Add a `Triangle` class that extends `Shape`, storing `base` and `height`, with `area()` returning `base * height / 2`. Add it to the list in `main` and confirm the loop works unchanged.

**Key takeaway:** overriding (same signature, subclass, runtime) is polymorphism in action; overloading (different parameters, same class, compile time) is a different tool.
