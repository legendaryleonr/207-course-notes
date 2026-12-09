# Written exercise answers

My answers to the written questions in the course notes.

## Chapter 3: UML and Java

### Question 1: Account declarations

Both accounts extend `Account`, but only `SavingsAccount` implements `InterestBearing` (dashed arrow).
The subclass constructors call `super(balance)` because `Account` has no no-arg constructor.

```java
abstract class Account {
    protected double balance;
    public Account(double balance) { this.balance = balance; }
    public void deposit(double amount) { /* ... */ }
    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;
    public ChequingAccount(double balance) { super(balance); }
    public boolean withdraw(double amount) { /* ... */ }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;
    public SavingsAccount(double balance) { super(balance); }
    public boolean withdraw(double amount) { /* ... */ }
    public void addInterest() { /* ... */ }
}
```

### Question 2: Vehicle diagram

My diagram is in [`vehicles-uml-starter.puml`](../plantuml/exercises/vehicles-uml-starter.puml).
`Vehicle` (abstract) <- `Car` <- `ElectricCar` with solid arrows, and `ElectricCar` implements `Chargeable` with a dashed arrow.

![Vehicle diagram](../plantuml/exercises/vehicles-uml-starter.png)
