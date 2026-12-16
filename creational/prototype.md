# Prototype Pattern

> **Category:** Creational design pattern  
> **Intent:** Create new objects by copying an existing, already-configured object (a *prototype*) instead of building each object from scratch.

## 1. The problem Prototype solves

Imagine a document application that creates hundreds of customer profiles from a few standard configurations. Every profile has nested data, preferences, and default settings.

You could construct every profile from scratch:

```java
CustomerProfile profile = new CustomerProfile(
    "New customer",
    new Address("Cairo"),
    List.of("email")
);
```

That is fine for a simple object. But in a more complex system, constructing and configuring every instance may be expensive or repetitive. You may also not know the object's exact concrete class at the point where you need a new instance.

**Prototype's idea:** configure a representative object once, then ask it to create independent copies of itself.

```java
CustomerProfile anotherProfile = prototype.copy();
```

The copy starts with the prototype's configuration, but it must have independent mutable state where independence is required.

## The idea in one picture

A photocopier does not care what is on the page. It produces another one just like it.

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +clone() Shape
        +draw()
    }
    class Circle {
        -radius int
        -style Style
        +clone() Shape
    }
    class Rectangle {
        +clone() Shape
    }
    Shape <|.. Circle
    Shape <|.. Rectangle
    Circle ..> Circle : returns a copy
```

## 2. Structure and participants

| Participant | Responsibility |
|---|---|
| **Prototype** | Declares a copying operation, such as `copy()`. |
| **Concrete Prototype** | Implements copying for its own type and knows which state must be copied. |
| **Client** | Requests a copy without needing to reconstruct the object itself. |
| **Prototype Registry** *(optional)* | Stores named prototypes and returns copies on request. |

The registry is useful when clients select a starting configuration by a key such as `"standard-customer"` or `"premium-customer"`. It is not a required part of the pattern.

## 3. Java example: copying a configured customer profile

This example deliberately includes a mutable nested object and a mutable collection. It demonstrates why choosing between a shallow copy and a deep copy matters.

### Step 1: Define the Prototype contract

```java
public interface Prototype<T> {
    T copy();
}
```

The generic return type lets an implementation return its own concrete type, so callers do not need to cast the result.

### Step 2: Create a mutable nested object

```java
public final class Address {
    private String city;

    public Address(String city) {
        this.city = city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    public Address copy() {
        return new Address(city);
    }

    @Override
    public String toString() {
        return "Address{city='" + city + "'}";
    }
}
```

### Step 3: Implement the Concrete Prototype

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public final class CustomerProfile implements Prototype<CustomerProfile> {
    private final String name;
    private final Address address;
    private final List<String> preferences;

    public CustomerProfile(
            String name,
            Address address,
            List<String> preferences) {
        this.name = Objects.requireNonNull(name, "name");
        // Defensive copies prevent callers from retaining mutable references.
        this.address = Objects.requireNonNull(address, "address").copy();
        this.preferences = new ArrayList<>(
                Objects.requireNonNull(preferences, "preferences"));
    }

    @Override
    public CustomerProfile copy() {
        // The constructor copies the Address and preferences list.
        return new CustomerProfile(name, address, preferences);
    }

    public void changeCity(String city) {
        address.setCity(city);
    }

    public void addPreference(String preference) {
        preferences.add(Objects.requireNonNull(preference, "preference"));
    }

    @Override
    public String toString() {
        return "CustomerProfile{name='" + name + "', "
                + "address=" + address + ", preferences=" + preferences + "}";
    }
}
```

Notice that `copy()` does not just copy the `Address` reference. The constructor creates a new `Address` and a new list. The copied profile can therefore change its city or preferences without changing the original profile.

### Step 4: Use the prototype

```java
import java.util.List;

public class PrototypeDemo {
    public static void main(String[] args) {
        CustomerProfile prototype = new CustomerProfile(
                "New customer",
                new Address("Cairo"),
                List.of("email")
        );

        CustomerProfile first = prototype.copy();
        CustomerProfile second = prototype.copy();

        first.changeCity("Alexandria");
        first.addPreference("SMS");

        System.out.println("First:  " + first);
        System.out.println("Second: " + second);
        System.out.println("Source: " + prototype);
    }
}
```

Expected output:

```text
First:  CustomerProfile{name='New customer', address=Address{city='Alexandria'}, preferences=[email, SMS]}
Second: CustomerProfile{name='New customer', address=Address{city='Cairo'}, preferences=[email]}
Source: CustomerProfile{name='New customer', address=Address{city='Cairo'}, preferences=[email]}
```

**What this proves:** both copies start with the prototype's configuration, but changing one copy does not affect the other copy or the original.

## 4. Optional: Prototype Registry

A registry (sometimes called a prototype manager) keeps reusable prototypes under known keys. A client asks the registry for a copy rather than knowing which class to instantiate.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public final class PrototypeRegistry<T extends Prototype<T>> {
    private final Map<String, T> prototypes = new HashMap<>();

    public void register(String key, T prototype) {
        prototypes.put(
                Objects.requireNonNull(key, "key"),
                Objects.requireNonNull(prototype, "prototype").copy()
        );
    }

    public T create(String key) {
        T prototype = prototypes.get(key);
        if (prototype == null) {
            throw new IllegalArgumentException("Unknown prototype: " + key);
        }
        return prototype.copy();
    }
}
```

Example use:

```java
PrototypeRegistry<CustomerProfile> registry = new PrototypeRegistry<>();

registry.register("standard", new CustomerProfile(
        "New customer",
        new Address("Cairo"),
        List.of("email")
));

CustomerProfile customer = registry.create("standard");
```

The registry stores a copy at registration time and returns a fresh copy for each request. This reduces the risk that a caller mutates the registry's stored prototype.

For a highly concurrent application, protect registry updates appropriately (for example, use a `ConcurrentHashMap`) and treat registered prototypes as read-only templates. A concurrent map alone does not make a mutable prototype safe to share.

## 5. Shallow copy vs. deep copy

This is one of the most important Prototype concepts and a frequent interview topic.

### Shallow copy

A shallow copy creates a new outer object, but its nested object references are shared.

```java
// Conceptual example — both profiles point to the same Address.
copy.address = original.address;
```

If `copy.address.setCity("Alexandria")` is called, the original's address changes too.

### Deep copy

A deep copy also copies the mutable objects that should be independent.

```java
copy.address = original.address.copy();
copy.preferences = new ArrayList<>(original.preferences);
```

Now the outer object and its mutable nested state are independent.

**Do not deep-copy blindly.** Immutable values such as `String`, `Integer`, or immutable value objects can usually be safely shared. Copy mutable state when the new object must own it independently. The correct depth depends on the domain and the ownership rules.

## 6. Java's `Cloneable` and `Object.clone()`

Java has a built-in cloning mechanism, but it is not automatically the best way to implement Prototype.

- `Cloneable` is a marker interface; it does not declare a public `clone()` method.
- `Object.clone()` is protected and performs a **shallow field copy** by default.
- Calling `super.clone()` does not run the normal constructor chain.
- Mutable nested fields still refer to the same objects unless you explicitly copy them.
- The API can make invariants and copy semantics harder to understand.

For ordinary application code, an explicit `copy()` method or copy constructor is often clearer because it documents exactly what is copied. Use `Cloneable` only when its semantics are understood and required by the codebase or API.

## 7. When should you use Prototype?

Use it when:

1. **Creating an object from scratch is expensive or repetitive.** A configured template can be copied and adjusted instead of rebuilt every time.
2. **The exact concrete type is determined at runtime.** The client can copy an object through a common prototype interface without knowing its class.
3. **You need many objects based on a small set of presets.** Examples include game entity templates, document templates, workflow configurations, and preconfigured test fixtures.
4. **You want to avoid a large construction hierarchy.** You can register or pass ready-made prototypes instead of adding a creator subclass for every variation.

Use the pattern only when copying is genuinely useful. For a small object with a simple constructor, ordinary construction is usually clearer.

## 8. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Creates configured objects without repeating setup. | Correct copying can be difficult for complex object graphs. |
| Can avoid coupling clients to concrete classes. | Deep copying may be expensive. |
| New prototypes can be introduced and registered without changing client logic. | Copy behavior must preserve invariants and ownership rules. |
| Can reduce the need for many factory subclasses. | Cycles, shared references, and external resources complicate copying. |

## 9. Real-world design considerations

- **External resources:** Do not blindly copy database connections, sockets, file handles, threads, locks, or transactions. These represent live resources with ownership and lifecycle rules. Create or acquire a fresh resource through the appropriate API instead.
- **Object graphs:** If multiple fields point to the same nested object, decide whether the copy should preserve that shared relationship or create separate nested copies. A naive recursive deep copy can accidentally break identity relationships or loop forever on cyclic graphs.
- **Immutability:** Immutable nested objects are safe to share. Mutable prototypes should not be modified after registration if many clients use them as templates.
- **Validation:** A copy operation should leave the new object in a valid state. If copying requires changing business invariants, use an explicit copy method that makes those decisions visible.
- **Performance:** Benchmark before assuming copying is cheaper than construction. Deep copying a large graph may cost more than creating a new object.
- **Testing:** Test both value equality and independence. Mutate a copied object's nested state and verify that the source and other copies remain unchanged where isolation is expected.

## 10. Prototype vs. other creational patterns

| Pattern | Main question it answers | Typical example |
|---|---|---|
| **Factory Method** | Which concrete product should a creator provide? | A road creator provides a truck; a sea creator provides a ship. |
| **Abstract Factory** | Which compatible family of products should be created? | A Windows factory provides Windows buttons and checkboxes. |
| **Builder** | How should a complex object be assembled step by step? | Configure an HTTP request with a URL, headers, and timeout. |
| **Prototype** | Can I create a new object by copying this configured one? | Copy a standard customer profile or game character template. |

### Relationship with Factory Method

Both patterns separate clients from concrete construction details, but they use different mechanisms:

- Factory Method delegates creation to an overridable method, usually in creator subclasses.
- Prototype delegates creation to an existing object's copy operation.

Prototype does not require creator inheritance to introduce a new configured variant. A client can register or receive a new prototype object at runtime.

## 11. Interview questions and answers

**Q1. What is the Prototype pattern?**  
A creational pattern that creates new objects by copying existing configured instances rather than constructing them from scratch.

**Q2. What is the difference between shallow copy and deep copy?**  
A shallow copy duplicates the outer object but shares nested references. A deep copy also duplicates the mutable nested state that must be independent.

**Q3. Does Prototype require Java's `Cloneable` interface?**  
No. The pattern only requires a copying operation. An explicit `copy()` method or copy constructor is often easier to maintain.

**Q4. What is a Prototype Registry?**  
An optional component that stores prototypes under keys and returns copies when clients request them.

**Q5. When is Prototype better than Factory Method?**  
When useful instances are already configured and copying them is simpler than reconstructing them or creating more creator subclasses.

**Q6. What are the risks of cloning an object with nested mutable fields?**  
A shallow copy can accidentally share state. The implementation must define which fields are shared, copied, reset, or recreated.

**Q7. Is Prototype always faster than using `new`?**  
No. Copying—especially deep copying—can be expensive. Measure the real construction and copy costs.

**Q8. Is a Prototype Registry mandatory?**  
No. A client can hold a prototype directly and call `copy()`. A registry is useful when prototypes need to be selected by name or configuration.

## 12. Quick revision

- **Intent:** Create objects by copying existing prototypes.
- **Core operation:** `copy()` (or an equivalent clone/copy constructor).
- **Key decision:** Define shallow vs. deep copy semantics.
- **Optional participant:** Prototype Registry.
- **Best fit:** Repeated creation from configured templates or runtime-selected concrete objects.
- **Main risk:** Accidentally sharing mutable state or copying resources that should not be cloned.

> **Remember:** Prototype is not simply “use `clone()`.” It is the design decision to create new instances from existing, configured instances, with explicit and correct copy semantics.
