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

## Chapter 8: Program specification

### Question 1: Library analysis

Classes I kept: `Library`, abstract `Item`, `Book`, `DVD`, `ReferenceItem`, `Member`, `Librarian`, `Loan`, `Hold`, plus a `Borrowable` interface; title, catalogue number, member number, loan period and late fee are just fields.
Only `Book` and `DVD` implement `Borrowable` so reference items can't be borrowed, and I didn't give `Member` and `Librarian` a shared parent since the spec gives them nothing in common.

![Library diagram](../plantuml/exercises/library-uml-starter.png)

### Question 2: Placing a hold

`Member.placeHold` asks `Library.placeHold`, which finds the item, checks `isOnLoan` against its active `Loan`s, and if it is on loan creates a `Hold` and saves it in its `holds` list.
I made `Library` know whether an item is on loan since it already stores the loans; the other option is a `currentLoan` field on each item, which is a faster check but can get out of sync with the loan list.

### Question 3: Reserve a study room

**Name:** Reserve a study room. **Actor:** Student. **Preconditions:** student is signed in and picked a room, date and time. **Trigger:** student submits the request. **Success:** reservation saved with no overlap and a confirmation shown.

**Main scenario:** 1. Student submits the room and time. 2. System checks the room is still free. 3. System records the reservation. 4. System shows the confirmation.

**Extension 2a:** room got booked by someone else, so the system says it's unavailable and nothing is saved.
**Extension 2b:** end time isn't after start time, so the system asks the student to fix it and nothing changes.

## Chapter 9: Design principles

### Java features and SOLID

Interfaces as reference types line up with DIP (like `Manager` using `IWorker`), and generics line up with OCP since `Box.max` works for any `Comparable` type without new code.
`private` fields help SRP by keeping each class in charge of its own state, and calling the parent constructor helps LSP by keeping the parent's setup valid.

### Which principle does Report violate?

SRP, because building the text, saving to a file and emailing are three separate reasons to change.
I'd keep text in `Report` and move the other two into `ReportFileWriter` and `ReportEmailer`.

## Chapter 10: Layered architectures

**What does a policy look like in code?** It can be anything from one `if` (only place a hold if the item is on loan) to a whole class that enforces a rule.
What makes it high or low level is how close it is to input/output, not its size.

**Is an event listener high or low level?** Low level, since the UI framework calls it directly with the raw click or key event.
It should just pass the request on to a controller instead of doing business logic.

**What level are entities?** The highest level, because they hold the core rules of the problem domain.
That's why they can't depend on UI or database classes.

**Why are layers so common?** Each layer only needs to know what the layer below offers, so layers can be understood, tested and swapped separately.
The cost is some extra indirection when a change touches every layer.
