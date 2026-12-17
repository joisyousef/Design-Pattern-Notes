# Decorator Design Pattern

Decorator is a **structural design pattern** that adds responsibilities to an object dynamically by wrapping it in another object that implements the same interface.

The key idea is that a decorator **has a component and is also a component**. Because the wrapper follows the same interface as the object it wraps, decorators can be combined and the client can use the final object without knowing how many wrappers it contains.

## 1. The problem Decorator solves

Imagine an application that sells coffee. It starts with a few drinks, such as Espresso and House Blend. Later, customers want optional additions:

- Milk
- Mocha
- Whipped cream
- Extra espresso shot

A first approach might create a separate class for every combination:

```text
EspressoWithMilk
EspressoWithMocha
EspressoWithMilkAndMocha
EspressoWithMilkAndMochaAndWhippedCream
HouseBlendWithMilk
HouseBlendWithMocha
...
```

This creates a **class explosion**. Inheritance alone is awkward because every new combination can require another subclass.

Another approach is to add many flags and conditionals to one class, but that can make the class difficult to maintain.

Decorator lets us start with a basic drink and wrap it with optional additions. Each wrapper adds one responsibility without changing the original drink class.

## 2. Structure and participants

| Participant | Responsibility |
|---|---|
| Component | Declares the common interface for the original object and its decorators. |
| Concrete Component | The original object being decorated. |
| Base Decorator | Implements the Component interface and stores a reference to another Component. |
| Concrete Decorator | Adds a responsibility before or after delegating to the wrapped component. |
| Client | Uses the Component interface and can compose decorators. |

The defining relationship is:

```text
Client
  |
  v
Component interface
  ^
  |
  +-------------------------+
  |                         |
Concrete Component      Base Decorator
                            |
                            +-- holds a Component reference
                            |
                       Concrete Decorator(s)
```

A decorator must preserve the component's public contract. It can add behavior, but it should remain usable wherever the original Component is expected.

## 3. Java example: building a coffee order

We will model a beverage and add-ons. Each decorator wraps another `Beverage`, adds to its description and price, and delegates to the wrapped object.

### Complete runnable example

Save this as `DecoratorDemo.java`:

```java
import java.math.BigDecimal;

// 1. Component: the common contract.
interface Beverage {
    String description();
    BigDecimal cost();
}

// 2. Concrete Components: the original objects.
final class Espresso implements Beverage {
    @Override
    public String description() {
        return "Espresso";
    }

    @Override
    public BigDecimal cost() {
        return new BigDecimal("2.00");
    }
}

final class HouseBlend implements Beverage {
    @Override
    public String description() {
        return "House Blend";
    }

    @Override
    public BigDecimal cost() {
        return new BigDecimal("1.50");
    }
}

// 3. Base Decorator: is-a Beverage and has-a Beverage.
abstract class BeverageDecorator implements Beverage {
    protected final Beverage beverage;

    protected BeverageDecorator(Beverage beverage) {
        if (beverage == null) {
            throw new IllegalArgumentException("Beverage cannot be null");
        }
        this.beverage = beverage;
    }
}

// 4. Concrete Decorators: add one responsibility each.
final class Milk extends BeverageDecorator {
    Milk(Beverage beverage) {
        super(beverage);
    }

    @Override
    public String description() {
        return beverage.description() + ", Milk";
    }

    @Override
    public BigDecimal cost() {
        return beverage.cost().add(new BigDecimal("0.50"));
    }
}

final class Mocha extends BeverageDecorator {
    Mocha(Beverage beverage) {
        super(beverage);
    }

    @Override
    public String description() {
        return beverage.description() + ", Mocha";
    }

    @Override
    public BigDecimal cost() {
        return beverage.cost().add(new BigDecimal("0.75"));
    }
}

final class WhippedCream extends BeverageDecorator {
    WhippedCream(Beverage beverage) {
        super(beverage);
    }

    @Override
    public String description() {
        return beverage.description() + ", Whipped Cream";
    }

    @Override
    public BigDecimal cost() {
        return beverage.cost().add(new BigDecimal("0.40"));
    }
}

// 5. Client: composes components and decorators through the same interface.
public class DecoratorDemo {
    public static void main(String[] args) {
        Beverage order = new WhippedCream(
            new Mocha(
                new Milk(
                    new Espresso()
                )
            )
        );

        System.out.println(order.description());
        System.out.println("Total: $" + order.cost());
    }
}
```

Compile and run:

```bash
javac DecoratorDemo.java
java DecoratorDemo
```

Output:

```text
Espresso, Milk, Mocha, Whipped Cream
Total: $3.65
```

### What makes this Decorator?

Look at the base decorator:

```java
abstract class BeverageDecorator implements Beverage {
    protected final Beverage beverage;
}
```

It both **implements `Beverage`** and **contains another `Beverage`**. That is the central structure of the pattern.

Each concrete decorator delegates to the wrapped object and adds its own behavior:

```java
@Override
public BigDecimal cost() {
    return beverage.cost().add(new BigDecimal("0.50"));
}
```

Milk does not need to know whether it wraps an Espresso, House Blend, or another decorated beverage. It only knows the `Beverage` contract.

## 4. Understand the wrapping and delegation order

This expression:

```java
Beverage order = new WhippedCream(
    new Mocha(
        new Milk(
            new Espresso()
        )
    )
);
```

creates this chain:

```text
WhippedCream
    |
    v
  Mocha
    |
    v
  Milk
    |
    v
  Espresso
```

When `order.cost()` is called:

1. `WhippedCream` asks `Mocha` for its cost and adds `$0.40`.
2. `Mocha` asks `Milk` for its cost and adds `$0.75`.
3. `Milk` asks `Espresso` for its cost and adds `$0.50`.
4. `Espresso` returns `$2.00`.

The total is `$2.00 + $0.50 + $0.75 + $0.40 = $3.65`.

The same nested delegation happens for `description()`.

**Important:** Decorator order can matter. If decorators transform data, validate input, log calls, compress output, or handle errors, wrapping A around B may behave differently from wrapping B around A.

## 5. When should you use Decorator?

Use it when you need to add optional, combinable responsibilities to individual objects without creating a subclass for every combination.

### A. Add behavior dynamically

A user may choose different coffee additions at runtime. The application composes the requested decorators instead of selecting a class for every possible combination.

### B. Extend a class you cannot modify

You may need extra behavior around a third-party object but cannot change its source code. If it implements an interface you can wrap, a decorator can add the behavior while preserving that interface.

### C. Build processing pipelines

Decorators can wrap streams or other processing components to add buffering, compression, encryption, metrics, or logging. Java's I/O API is a well-known example:

```java
InputStream input = new BufferedInputStream(
    new FileInputStream("data.txt")
);
```

`BufferedInputStream` wraps another `InputStream` and provides buffering while keeping the `InputStream` contract.

Other examples include output streams wrapped in compression or data streams, and application components wrapped with caching or instrumentation.

## 6. Production considerations

| Concern | What to consider |
|---|---|
| Order | Wrapping order may change behavior; define and test the intended order. |
| Object identity | The decorated object is a different object from the original; don't rely on concrete-class checks. |
| Interface design | Keep the Component contract meaningful for both the original object and every decorator. |
| State | Stateful decorators need clear lifecycle and thread-safety rules. |
| Error handling | Decide whether wrappers propagate, translate, retry, or record exceptions. |
| Debugging | Long wrapper chains can make call paths harder to inspect. |
| Performance | Each wrapper adds a level of delegation; usually small, but measure in hot paths. |

A decorator should generally preserve the contract of the wrapped Component. Avoid silently changing the meaning of methods in surprising ways.

## 7. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Adds behavior without modifying the original class. | Creates additional small classes/objects. |
| Avoids many subclasses for feature combinations. | Many wrappers can make debugging harder. |
| Responsibilities can be combined at runtime. | Wrapping order can affect behavior. |
| Follows composition over inheritance. | A decorator may not expose methods unique to the concrete wrapped class. |
| Supports the Open/Closed Principle when adding new decorators. | The abstraction can be excessive for a small, fixed set of behaviors. |

## 8. Decorator vs related patterns

These patterns can all involve wrapping or delegating to another object, but their intentions differ.

| Pattern | Main intention |
|---|---|
| Adapter | Converts an interface so incompatible classes can work together. |
| Decorator | Adds responsibilities while preserving the Component interface. |
| Proxy | Controls or manages access to another object. |
| Composite | Combines objects into a tree and treats groups and individual objects uniformly. |
| Facade | Provides a simpler interface to a complex subsystem. |
| Bridge | Separates an abstraction from its implementation so both can vary independently. |

### Decorator vs Adapter

- **Decorator:** Keeps the same interface and adds behavior.
- **Adapter:** Changes or translates the interface expected by the client.

### Decorator vs Proxy

Both commonly hold a reference to another object and implement the same interface.

- **Decorator** focuses on adding responsibilities, such as buffering or compression.
- **Proxy** focuses on controlling access, such as lazy loading, access checks, or remote access.

Their structures can look alike; their intent is what distinguishes them.

### Decorator vs Composite

- **Decorator** usually wraps one component to extend its behavior.
- **Composite** contains multiple components to represent a part-whole hierarchy.

## 9. Common mistakes

1. **Calling every wrapper a Decorator.** The wrapper should implement the same Component abstraction and add responsibility while preserving its contract.
2. **Using inheritance for every feature combination.** This brings back the class explosion Decorator is meant to avoid.
3. **Changing the interface unintentionally.** If the client must use a different interface, you may need Adapter instead.
4. **Ignoring wrapper order.** Test the actual order when behavior is not commutative.
5. **Overengineering.** If there are only one or two fixed variants, a simple implementation may be clearer.

## 10. Advanced interview questions

**Q1. What problem does Decorator solve?**

It adds responsibilities to an object dynamically without modifying its class or creating subclasses for every possible feature combination.

**Q2. What is the defining relationship in Decorator?**

A decorator implements the same Component interface as the object it wraps and holds a reference to another Component.

**Q3. Why is composition central to Decorator?**

Composition allows a decorator to delegate to the wrapped object and add behavior before or after that delegation. Multiple decorators can be stacked at runtime.

**Q4. Does Decorator change the interface?**

Normally no. It preserves the Component interface so decorated and undecorated objects can be used interchangeably.

**Q5. How is Decorator different from inheritance?**

Inheritance adds behavior through a fixed class hierarchy. Decorator composes behavior around individual objects at runtime, allowing combinations without creating a subclass for each one.

**Q6. Can decorators be chained?**

Yes. A decorator is itself a Component, so it can be wrapped by another decorator.

**Q7. Does the order of decorators matter?**

Sometimes. If the added behaviors affect one another, changing the wrapping order can change the result. For example, compressing then encrypting is not the same operation as encrypting then compressing.

**Q8. Give a standard Java example of Decorator.**

Java I/O streams. For example, `BufferedInputStream` wraps another `InputStream` to add buffering while retaining the `InputStream` interface.

**Q9. How does Decorator support the Open/Closed Principle?**

New responsibilities can be introduced through new decorator classes without modifying existing concrete components or existing decorators, as long as they use the same Component abstraction.

## 11. Quick revision

- **Intent:** Add responsibilities to an object dynamically.
- **Structure:** Same Component interface + wrapper holding a Component.
- **Key mechanism:** Composition and delegation.
- **Best example:** Java I/O streams.
- **Main benefit:** Combine optional behaviors without a subclass for every combination.
- **Main risk:** Too many wrappers and order-dependent behavior can make the system harder to follow.

**Remember:** A Decorator is both a Component and a wrapper around another Component. It preserves the interface while adding behavior.
