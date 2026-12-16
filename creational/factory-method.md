# Factory Method Pattern

> **Category:** Creational design pattern  
> **Main idea:** Let a subclass decide which concrete product to instantiate, while the creator's business logic works with the product abstraction.

## 1. The problem

Imagine a logistics application that originally delivers everything by truck. The first version might create trucks directly inside its delivery workflow:

```java
Truck truck = new Truck();
truck.deliver();
```

Later, the application must support ships, trains, or planes. If the delivery workflow directly creates and uses concrete classes, it becomes coupled to those classes. A common first attempt is to add conditionals everywhere:

```java
if (type.equals("TRUCK")) {
    // create and use a Truck
} else if (type.equals("SHIP")) {
    // create and use a Ship
}
```

As more transport types are added, these conditionals spread and become difficult to maintain.

## The idea in one picture

A delivery company plans routes the same way for every shipment. Road, sea, and air branches each supply their own vehicle. Head office writes the plan once and never names a truck.

```mermaid
classDiagram
    class Logistics {
        +planDelivery()
        +createTransport()* Transport
    }
    class RoadLogistics {
        +createTransport() Transport
    }
    class SeaLogistics {
        +createTransport() Transport
    }
    class Transport {
        <<interface>>
        +deliver()
    }
    Logistics <|-- RoadLogistics
    Logistics <|-- SeaLogistics
    Logistics ..> Transport : creates
```

## 2. Definition

**Factory Method is a creational design pattern that defines a method for creating a product, but lets subclasses decide which concrete product to return.**

The creator's main business logic uses the product interface. It does not need to know the concrete product class.

The central separation is:

- **Creation:** handled by the factory method.
- **Usage:** handled by the creator's business logic, which depends on an abstraction.

Factory Method does not mean "never use `new`". Concrete creators will usually use `new`; the point is to keep concrete construction out of code that should not depend on concrete classes.

## 3. Structure and responsibilities

| Participant | Responsibility |
|---|---|
| **Product** | Interface or abstract class shared by the objects being created. |
| **Concrete Product** | Implements the Product interface, e.g. `Truck` or `Ship`. |
| **Creator** | Declares the factory method and usually contains business logic that uses the product. |
| **Concrete Creator** | Overrides the factory method to return a particular Concrete Product. |
| **Client** | Chooses or receives a creator and works through the abstractions. |

A useful detail: creating products is not necessarily the creator's main responsibility. The creator may represent a larger workflow and call its factory method as one step in that workflow.

## 4. Java example: logistics application

The following is a complete example that can be saved as `FactoryMethodDemo.java` and run with Java 17 or later.

```java
interface Transport {
    void deliver();
}

class Truck implements Transport {
    @Override
    public void deliver() {
        System.out.println("Delivering cargo by road using a truck.");
    }
}

class Ship implements Transport {
    @Override
    public void deliver() {
        System.out.println("Delivering cargo by sea using a ship.");
    }
}

abstract class Logistics {
    // Factory Method: subclasses decide which Transport to create.
    protected abstract Transport createTransport();

    // Business logic: works with the Transport abstraction.
    public void planDelivery() {
        System.out.println("Preparing the delivery...");
        Transport transport = createTransport();
        transport.deliver();
    }
}

class RoadLogistics extends Logistics {
    @Override
    protected Transport createTransport() {
        return new Truck();
    }
}

class SeaLogistics extends Logistics {
    @Override
    protected Transport createTransport() {
        return new Ship();
    }
}

public class FactoryMethodDemo {
    public static void main(String[] args) {
        Logistics logistics = new RoadLogistics();
        logistics.planDelivery();

        System.out.println("---");

        logistics = new SeaLogistics();
        logistics.planDelivery();
    }
}
```

**Expected output:**

```text
Preparing the delivery...
Delivering cargo by road using a truck.
---
Preparing the delivery...
Delivering cargo by sea using a ship.
```

### What happens at runtime?

1. The client creates or receives a concrete creator, such as `SeaLogistics`.
2. The client calls `planDelivery()` on the `Logistics` reference.
3. `planDelivery()` calls `createTransport()`.
4. Java's dynamic dispatch invokes `SeaLogistics.createTransport()`.
5. The method returns a `Ship`, but the workflow stores it as a `Transport` and calls `deliver()`.

The important point is that `Logistics.planDelivery()` never needs to say `new Truck()` or `new Ship()`.

## 5. How does a framework let users customize its components?

Suppose a UI framework has a default `Button` and a workflow that renders it:

```java
class Button {
    public void render() {
        System.out.println("Rendering a standard button");
    }
}

class RoundButton extends Button {
    @Override
    public void render() {
        System.out.println("Rendering a round button");
    }
}

class UIFramework {
    // The framework's overridable creation point.
    protected Button createButton() {
        return new Button();
    }

    public void renderScreen() {
        Button button = createButton();
        button.render();
    }
}

class UIWithRoundButtons extends UIFramework {
    @Override
    protected Button createButton() {
        return new RoundButton();
    }
}
```

The application must instantiate or configure `UIWithRoundButtons` rather than the default `UIFramework`. The framework does **not** discover the subclass automatically. Once the customized framework is used, the inherited `renderScreen()` method calls the overridden `createButton()` through dynamic dispatch.

## 6. When should you use Factory Method?

Use it when:

- A creator's workflow needs a product, but the concrete product can vary.
- You expect new product types to be added and want extensions to happen through new creator subclasses.
- You are building a library or framework and want users to customize which components are created.
- Product construction is sufficiently complex or variable that separating it from the workflow makes the code easier to maintain.
- The factory method needs to return an existing object from a cache or pool rather than always creating a new instance. A factory method is not required to call `new` every time.

### When not to use it

Do not introduce a subclass hierarchy just to avoid one simple `new` expression. If object creation is straightforward and unlikely to vary, direct construction is often clearer.

## 7. Benefits and trade-offs

**Benefits**

- Reduces coupling between business logic and concrete product classes.
- Supports the Open/Closed Principle when adding new product/creator variants without changing existing creator logic.
- Applies the Single Responsibility Principle by separating product construction from product-using workflow code.
- Gives framework users a defined extension point.

**Trade-offs**

- Adds creator subclasses and additional indirection.
- The client still needs a way to select or receive the correct concrete creator.
- If every small object gets its own factory hierarchy, the design becomes unnecessarily complicated.
- Adding a new product may require adding a matching creator subclass.

## 8. Important distinctions

### Factory Method vs. Simple Factory

A **Simple Factory** is a common idiom, not one of the original GoF patterns. It often uses one method with a `switch` or `if` statement to choose a concrete class:

```java
Transport createTransport(String type) {
    return switch (type) {
        case "TRUCK" -> new Truck();
        case "SHIP" -> new Ship();
        default -> throw new IllegalArgumentException("Unknown type: " + type);
    };
}
```

The GoF **Factory Method** pattern uses inheritance and overriding: subclasses of the Creator provide the product.

### Factory Method vs. Abstract Factory

- **Factory Method:** delegates the creation of a product to a creator subclass.
- **Abstract Factory:** provides an interface for creating a family of related products.

An Abstract Factory is often implemented using several factory methods, one for each product type. See [Abstract Factory](abstract-factory.md).

### Factory Method vs. Builder

- **Factory Method:** which concrete product should be supplied?
- **Builder:** how should a complex object be assembled step by step?

See [Builder](builder.md).

## 9. Common mistakes

1. **Calling any class with a `create()` method Factory Method.** A static utility that chooses a class is usually a Simple Factory, not the GoF Factory Method structure.
2. **Putting concrete products back into the creator workflow.** The creator should normally use the Product interface after calling the factory method.
3. **Thinking all conditionals disappear.** The application still has to select a creator somewhere, often at startup or in dependency-injection configuration. The goal is to prevent product-selection logic from being scattered through business workflows.
4. **Assuming the factory method must always create a new object.** It may return a cached, pooled, or otherwise supplied object.
5. **Overusing inheritance.** Prefer the pattern when the extension point and creator hierarchy provide real value.

## 10. Interview questions

**Q1. What is the main purpose of Factory Method?**  
To let creator subclasses decide which concrete product is returned while keeping the creator's business logic dependent on a product abstraction.

**Q2. Why does it support the Open/Closed Principle?**  
A new variant can often be added by introducing a new Concrete Product and Concrete Creator, without changing the existing creator workflow. Some client configuration may still need to be updated to select the new creator.

**Q3. Does Factory Method remove all `if` or `switch` statements?**  
No. The decision about which creator to use must happen somewhere. The pattern localizes product construction and keeps that decision out of the creator's core workflow.

**Q4. Can the factory method return a cached object?**  
Yes. It may return a new instance, a cached instance, or an object obtained from a pool, depending on the design.

**Q5. What role does polymorphism play?**  
When the creator calls the factory method, Java dispatches the call to the implementation belonging to the runtime subclass.

**Q6. What is the main disadvantage?**  
The pattern can add many classes and an inheritance hierarchy, which may be excessive for simple or stable object creation.

## 11. Quick revision

Remember this sentence:

> **Factory Method separates product creation from product use by letting creator subclasses choose the concrete product.**

- Product = common abstraction.
- Concrete Product = actual implementation.
- Creator = workflow + factory method.
- Concrete Creator = overrides the factory method.
- Client = selects or receives a creator.

---

**Next:** [Abstract Factory](abstract-factory.md) creates related product families; [Builder](builder.md) constructs complex objects step by step.
