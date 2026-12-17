# Day 3: Encapsulation

Encapsulation means keeping an object's data **private** and letting other code reach it only through methods you control. Think of a bank account: you should not be able to set the balance to any random number from outside — every change should go through a door that checks the rules.

## The idea

- Make fields `private` so they cannot be changed directly from outside the class.
- Provide a **getter** to read a value.
- Provide a **setter** (or a meaningful method like `deposit`) to change a value — and validate the new value inside it.

## Example: BankAccount

```java
public class BankAccount {
    private String owner;
    private double balance; // private: nobody can touch this directly

    public BankAccount(String owner, double balance) {
        this.owner = owner;
        setBalance(balance); // reuse the validation below
    }

    public String getOwner() {
        return owner;
    }

    public double getBalance() {
        return balance;
    }

    public void setBalance(double balance) {
        if (balance < 0) {
            throw new IllegalArgumentException("Balance cannot be negative");
        }
        this.balance = balance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Deposit must be positive");
        }
        balance += amount;
    }

    public static void main(String[] args) {
        BankAccount account = new BankAccount("Thushan", 1000);
        account.deposit(250);
        System.out.println(account.getOwner() + ": " + account.getBalance());
        // account.balance = -500; // does not compile: balance is private
    }
}
```

## Why it matters

- **Protection:** invalid states (like a negative balance) become impossible to create.
- **Freedom to change:** you can change how data is stored inside the class without breaking code that uses the getters and setters.
- **Clear rules:** all the checks live in one place instead of being repeated everywhere.

## Common mistake

Making fields `public` "just to make it work", or writing setters that accept anything without checking. A setter with no validation gives you almost none of the benefit — the validation is the point.

## Mini exercise

Create a `Student` class with private fields `name` and `age`. Add getters, and a setter for `age` that rejects values below 0 or above 120. Try to break your own rule from `main` and see what happens.

**Key takeaway:** hide the data (`private`), expose safe doors (getters/setters with validation), and your objects can protect their own rules.
