# Day 6: Abstraction

Abstraction means showing **what** something does and hiding **how** it does it. When you press a payment button, you do not need to know how the card network works — you just need a `pay` method that works.

Java gives you two tools for this: **abstract classes** and **interfaces**.

## Abstract class vs interface

| | Abstract class | Interface |
| --- | --- | --- |
| Keyword | `abstract class`, child uses `extends` | `interface`, class uses `implements` |
| Can hold fields and constructors? | Yes | No instance fields or constructors |
| Can have finished methods? | Yes | Yes, with `default` |
| How many can a class use? | One (single inheritance) | Many |
| Best for | Closely related classes sharing code and state | A capability that unrelated classes can share |

## Example: Payment

```java
interface Payment {
    void pay(double amount); // what: pay this amount. How is up to each class.
}

class CardPayment implements Payment {
    private final String cardNumber;

    public CardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void pay(double amount) {
        String lastFour = cardNumber.substring(cardNumber.length() - 4);
        System.out.println("Paid " + amount + " by card ending " + lastFour);
    }
}

class CashPayment implements Payment {
    @Override
    public void pay(double amount) {
        System.out.println("Paid " + amount + " in cash");
    }
}

public class Main {
    public static void main(String[] args) {
        Payment payment = new CardPayment("1234567812345678");
        payment.pay(1500);

        payment = new CashPayment();
        payment.pay(500);
    }
}
```

The calling code only knows about `Payment`. Tomorrow you could add `BankTransferPayment` and the code that calls `pay(...)` would not change at all.

## When to use each

- Choose an **interface** when you are describing a capability ("can pay", "can fly", "can be saved") that different kinds of classes might have. This is the more flexible, more common choice.
- Choose an **abstract class** when subclasses are truly the same kind of thing and share fields, constructors, or a lot of finished code — like the `Shape` class from Day 5, which shared the `describe()` method.

## Mini exercise

Create a `Notification` interface with a `send(String message)` method. Implement it twice: `EmailNotification` and `SmsNotification`, each printing its own style of message. Store both in a list and send "Welcome!" through each.

**Key takeaway:** abstraction hides the how behind a simple what — use interfaces for capabilities, abstract classes for related classes that share state and code.
