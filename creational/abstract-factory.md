# Abstract Factory Pattern

> **Category:** Creational design pattern  
> **Main idea:** Create families of related objects through a common factory interface, without coupling client code to concrete classes.

## 1. The problem

Imagine you are building a cross-platform application. It needs buttons and checkboxes, but each operating system has its own visual style:

| Windows family | macOS family |
|---|---|
| `WindowsButton` | `MacButton` |
| `WindowsCheckbox` | `MacCheckbox` |

The application should not accidentally display a Windows button alongside a macOS checkbox. It should receive a consistent family of components.

If the application constructs each concrete class directly, platform-specific choices spread through the code. Abstract Factory moves those choices into dedicated factory implementations.

## The idea in one picture

You do not order a chair, a table, and a lamp separately and hope they match. You pick one furniture line, and it supplies all three in the same style.

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MacFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WinFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class Button {
        <<interface>>
    }
    class Checkbox {
        <<interface>>
    }
    UIFactory <|.. MacFactory
    UIFactory <|.. WinFactory
    MacFactory ..> Button : creates MacButton
    MacFactory ..> Checkbox : creates MacCheckbox
```

## 2. Definition

**Abstract Factory is a creational design pattern that provides an interface for creating families of related or dependent products without specifying their concrete classes.**

The key phrase is **families of related products**. A factory represents one variant or family, and its methods create the products belonging to that family.

Examples of families include:

- Windows UI components and macOS UI components.
- PostgreSQL-specific database components and MySQL-specific components.
- AWS-specific infrastructure adapters and Azure-specific adapters.
- Payment-provider-specific components, such as a gateway adapter and a refund adapter.

## 3. Structure and responsibilities

| Participant | Responsibility |
|---|---|
| **Abstract Factory** | Declares creation methods for each abstract product type in the family. |
| **Concrete Factory** | Implements those methods to create one consistent product family. |
| **Abstract Product** | Interface or abstract class for a product type, such as `Button`. |
| **Concrete Product** | Platform- or family-specific implementation, such as `WindowsButton`. |
| **Client** | Uses the abstract factory and product interfaces, not concrete implementations. |

A product family can contain different product types. For example, a GUI family contains both a button and a checkbox. Each family provides an implementation of every product type declared by the factory.

## 4. Java example: cross-platform UI

The following is a complete example that can be saved as `AbstractFactoryDemo.java` and run with Java 17 or later.

```java
// Abstract Products
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

// Windows Concrete Products
class WindowsButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering a Windows button");
    }
}

class WindowsCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering a Windows checkbox");
    }
}

// macOS Concrete Products
class MacButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering a macOS button");
    }
}

class MacCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering a macOS checkbox");
    }
}

// Abstract Factory
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Concrete Factories
class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

// Client: only depends on abstractions
class Application {
    private final Button button;
    private final Checkbox checkbox;

    public Application(GUIFactory factory) {
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void render() {
        button.render();
        checkbox.render();
    }
}

public class AbstractFactoryDemo {
    public static void main(String[] args) {
        // Choose the family at the application's composition point.
        GUIFactory factory = new WindowsFactory();
        Application app = new Application(factory);
        app.render();

        System.out.println("--- Switch product family ---");

        factory = new MacFactory();
        app = new Application(factory);
        app.render();
    }
}
```

**Expected output:**

```text
Rendering a Windows button
Rendering a Windows checkbox
--- Switch product family ---
Rendering a macOS button
Rendering a macOS checkbox
```

### What happens at runtime?

1. The application startup code chooses a concrete factory, such as `WindowsFactory`.
2. It passes that factory to `Application` through constructor injection.
3. `Application` asks the factory for a `Button` and a `Checkbox`.
4. The concrete factory returns the matching Windows implementations.
5. The application uses only the `Button` and `Checkbox` interfaces.

To switch families, the composition code supplies `MacFactory`. The `Application` class does not need to change.

## 5. Understanding compatibility

The pattern groups product creation by family. `WindowsFactory` creates Windows products, and `MacFactory` creates macOS products. This makes compatible combinations the natural result of using one factory consistently.

Be precise about the guarantee: Java's type system only guarantees that the factory returns objects implementing `Button` and `Checkbox`. The design and implementations are responsible for making those objects a compatible family. Abstract Factory does not magically verify semantic compatibility.

## 6. When should you use Abstract Factory?

Use it when:

### A. Your application needs multiple related products

For example, a payment integration may need a provider-specific set of components:

- Stripe gateway adapter + Stripe refund adapter.
- PayPal gateway adapter + PayPal refund adapter.

The factory can return a compatible set of provider-specific implementations.

### B. You need to keep product families consistent

Imagine a data-access layer with a database connection adapter and a query-dialect component:

- PostgreSQL connection adapter + PostgreSQL query dialect.
- MySQL connection adapter + MySQL query dialect.

The factory groups components that are designed to work together.

### C. You need to isolate platform- or provider-specific implementations

Examples include operating systems, cloud providers, database engines, UI themes, and external service providers.

### When not to use it

If you only create one product, Factory Method or a simple constructor may be enough. If the products are unrelated, grouping them in one factory may create an artificial abstraction. Use Abstract Factory when the products genuinely form a family and the family needs to be interchangeable.

## 7. Benefits and trade-offs

**Benefits**

- Keeps concrete product classes out of client business logic.
- Makes it easy to switch between product families.
- Centralizes creation of related products.
- Encourages consistent combinations of products.
- Supports adding a new family without changing the client that uses the factory interface.

**Trade-offs**

- Adds interfaces and concrete factory classes.
- Adding a new family is usually easy, but adding a new product type is expensive.
- The client still needs a way to choose the factory, usually through configuration, dependency injection, or application startup code.
- Too many product families can lead to a large number of classes.

## 8. The important extension trade-off

Abstract Factory is especially good at adding **new families**.

For example, adding Linux support usually means adding:

- `LinuxFactory`
- `LinuxButton`
- `LinuxCheckbox`

The existing `Application` can keep using `GUIFactory`.

However, suppose you add a new product type called `Slider`. You generally need to update:

1. The `GUIFactory` interface with `createSlider()`.
2. `WindowsFactory` to create a `WindowsSlider`.
3. `MacFactory` to create a `MacSlider`.
4. Every other concrete factory to create its matching slider.
5. The new product implementations.

This is the central trade-off: **new families are easy to add; new product types are harder to add.**

## 9. Important distinctions

### Abstract Factory vs. Factory Method

- **Factory Method** focuses on creating a product through an overridable method in a creator hierarchy.
- **Abstract Factory** focuses on creating a family of related products through one factory interface.

An Abstract Factory is often implemented using several factory methods, such as `createButton()` and `createCheckbox()`. That does not make the overall design merely Factory Method; the family of products is the defining idea.

See [Factory Method](factory-method.md).

### Abstract Factory vs. Builder

- **Abstract Factory:** Which family of compatible products should I create?
- **Builder:** What steps and configuration should I use to construct this complex object?

See [Builder](builder.md).

## 10. Using it with dependency injection

In a Spring application, the client can depend on the `GUIFactory`-style interface and receive one implementation through constructor injection. Configuration such as a Spring profile or a qualifier can determine which implementation is active.

Conceptually:

```java
@Service
class ApplicationService {
    private final PaymentProviderFactory factory;

    ApplicationService(PaymentProviderFactory factory) {
        this.factory = factory;
    }
}
```

The important design choice is that the service depends on the abstraction. The application's composition/configuration layer decides which concrete factory Spring should provide.

Do not assume dependency injection automatically makes a design Abstract Factory. The design is Abstract Factory only when the factory interface creates a family of related products.

## 11. Common mistakes

1. **Calling a factory that creates one unrelated object Abstract Factory.** The defining feature is a family of related product types.
2. **Putting concrete product classes in the client.** The client should normally use abstract product interfaces.
3. **Assuming compatibility is automatically enforced by the compiler.** The factory design groups compatible variants, but semantic compatibility depends on the implementations and contracts.
4. **Forgetting the product-type trade-off.** Adding a new family is easy; adding a new kind of product requires changing the factory contract and concrete factories.
5. **Overengineering.** Do not create a family abstraction if the products are not related or there is no real need to switch families.

## 12. Interview questions

**Q1. What is the main purpose of Abstract Factory?**  
To provide an interface for creating families of related products without exposing their concrete classes to the client.

**Q2. What is a product family?**  
A set of related products designed to be used together, such as a Windows button and Windows checkbox.

**Q3. What is easier: adding a new family or a new product type?**  
Adding a new family is easier. Adding a new product type usually requires changing the abstract factory and all concrete factories.

**Q4. How does Abstract Factory support the Open/Closed Principle?**  
The client can work with a newly introduced family through the existing factory and product interfaces. However, adding a new product type changes the factory contract, so the pattern does not make every kind of extension modification-free.

**Q5. Does Abstract Factory remove all conditionals?**  
No. The application must still select a concrete factory somewhere. The goal is to keep that selection out of the client business logic and centralize it in configuration or the composition root.

**Q6. Can Abstract Factory be implemented with Factory Methods?**  
Yes. Each creation method in the abstract factory is a factory method in the general sense. The overall pattern is Abstract Factory because those methods create a related product family.

## 13. Quick revision

Remember this sentence:

> **Abstract Factory creates families of related products through a common factory interface, keeping client code independent of concrete product classes.**

- Abstract Factory = creation contract for a product family.
- Concrete Factory = one family or variant.
- Abstract Product = interface for one product role.
- Concrete Product = implementation for a particular family.
- Client = uses factory and product abstractions.

---

**Related notes:** [Factory Method](factory-method.md) delegates the creation of a product to subclasses; [Builder](builder.md) constructs a complex object step by step.
