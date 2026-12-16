# Singleton Design Pattern

## 1. What is the Singleton Pattern?

**Singleton is a creational design pattern that ensures a class has only one instance within a defined scope and provides a single access point to that instance.**

In a typical Java application, that scope is usually one class loader. It does **not** automatically mean one instance across every JVM, server, container, or machine.

The pattern addresses two requirements:

1. Control instance creation so callers cannot freely create multiple instances.
2. Provide a consistent way for callers to access the shared instance.

Typical candidates include an application-wide in-memory registry, a shared configuration object, or a coordinator that genuinely must have one instance in the application scope. A Singleton is not automatically the right choice for every shared service.

## The idea in one picture

A building has one fuse box. Any room can reach it, but nobody installs a second one.

```mermaid
classDiagram
    class Singleton {
        -instance Singleton
        -Singleton()
        +getInstance() Singleton
        +doWork()
    }
    class ClientA
    class ClientB
    ClientA --> Singleton : getInstance()
    ClientB --> Singleton : getInstance()
```

## 2. The problem it solves

Imagine several parts of an application need access to the same in-memory configuration:

- The API layer reads a feature flag.
- A background worker reads retry settings.
- A scheduler reads maintenance settings.

Creating separate configuration objects could lead to inconsistent state or repeated expensive initialization. Singleton can provide one shared instance.

Without Singleton, callers might do this:

```java
AppConfig configA = new AppConfig();
AppConfig configB = new AppConfig();
```

With Singleton, callers obtain the managed instance through an accessor:

```java
AppConfig config = AppConfig.getInstance();
```

## 3. Structure and responsibilities

| Element | Responsibility |
| --- | --- |
| Singleton class | Owns and controls the single instance. |
| Private constructor | Prevents ordinary callers from creating instances with `new`. |
| Static instance reference | Holds the instance at the class level. |
| Static accessor | Returns the managed instance. |
| Client | Requests and uses the instance. |

The classic structure looks like this:

```text
Client
  |
  | calls getInstance()
  v
Singleton
  - private constructor
  - private static instance
  + public static getInstance()
```

The constructor is private, so normal code cannot instantiate the class directly. The class itself is responsible for creating and returning its instance.

## 4. Basic Java implementation

This is the simplest conceptual implementation, but it is **not thread-safe when initialized lazily**:

```java
public class BasicSingleton {
    private static BasicSingleton instance;

    private BasicSingleton() {
    }

    public static BasicSingleton getInstance() {
        if (instance == null) {
            instance = new BasicSingleton();
        }
        return instance;
    }
}
```

### Why can this fail with multiple threads?

Imagine two threads call `getInstance()` at almost the same time:

1. Thread A checks `instance == null` and sees `true`.
2. Thread B checks `instance == null` and also sees `true`.
3. Both threads construct an object.
4. Two instances have been created, violating the Singleton requirement.

This is a **race condition**. A check followed by an assignment is not an atomic operation.

For concurrent Java applications, use a thread-safe implementation.

## 5. Common thread-safe implementations

### A. Eager initialization

Create the instance when the class is initialized:

```java
public final class EagerSingleton {
    private static final EagerSingleton INSTANCE = new EagerSingleton();

    private EagerSingleton() {
    }

    public static EagerSingleton getInstance() {
        return INSTANCE;
    }
}
```

**Why is it thread-safe?** Java class initialization is coordinated by the JVM. The class is initialized once per class loader, and other threads see the initialized static field safely.

**Advantages:** Simple, thread-safe, no synchronization in the accessor.

**Disadvantage:** The object is created when the class is initialized, even if the application never uses it. This may be undesirable if creation is expensive or depends on resources that are not always needed.

### B. Synchronized accessor (lazy initialization)

Create the object only when first requested, and synchronize the accessor:

```java
public final class SynchronizedSingleton {
    private static SynchronizedSingleton instance;

    private SynchronizedSingleton() {
    }

    public static synchronized SynchronizedSingleton getInstance() {
        if (instance == null) {
            instance = new SynchronizedSingleton();
        }
        return instance;
    }
}
```

**Advantages:** Lazy and thread-safe; easy to understand.

**Disadvantage:** Every call acquires the class-level monitor, even after the instance exists. For many applications this overhead is small, but it may be unnecessary.

### C. Double-checked locking with `volatile`

This technique checks the instance before and after acquiring a lock:

```java
public final class DoubleCheckedSingleton {
    private static volatile DoubleCheckedSingleton instance;

    private DoubleCheckedSingleton() {
    }

    public static DoubleCheckedSingleton getInstance() {
        if (instance == null) {
            synchronized (DoubleCheckedSingleton.class) {
                if (instance == null) {
                    instance = new DoubleCheckedSingleton();
                }
            }
        }
        return instance;
    }
}
```

**Why is `volatile` essential here?** It prevents problematic instruction reordering around publication of the instance and establishes the required visibility guarantees between threads. Without `volatile`, this implementation is not reliably safe under the Java Memory Model.

**Advantages:** Lazy initialization; synchronization is used only during first creation (the fast path does not acquire the lock).

**Disadvantages:** More complicated and easier to implement incorrectly. Prefer the holder idiom below unless you have a specific reason to use double-checked locking.

### D. Initialization-on-demand holder idiom (recommended for lazy Java Singleton)

This uses a nested static class to defer initialization until `getInstance()` first accesses it:

```java
public final class AppConfig {
    private AppConfig() {
    }

    private static class Holder {
        private static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }
}
```

**Why does this work?** The nested `Holder` class is not initialized until it is first actively used. JVM class-initialization guarantees make its `INSTANCE` initialization thread-safe. No explicit `synchronized` or `volatile` is required.

**Advantages:** Lazy, thread-safe, concise, and avoids synchronization on every access.

**Trade-off:** It is a Java-specific idiom and may be less immediately familiar to developers who have not seen it before.

For a conventional lazily initialized Java Singleton, this is often the clearest choice.

### E. Enum Singleton

Java enums provide a concise and robust Singleton implementation:

```java
public enum ApplicationRegistry {
    INSTANCE;

    public void register(String name) {
        System.out.println("Registered: " + name);
    }
}
```

Usage:

```java
ApplicationRegistry.INSTANCE.register("orders-service");
```

**Why consider it?** The Java language and serialization mechanism provide strong guarantees for enum constants. Enum instances also resist reflective construction in ways ordinary Singleton classes do not.

**Advantages:** Simple, thread-safe initialization, serialization-safe by design, and resistant to reflective creation.

**Trade-offs:** An enum cannot extend another class, and the enum style may not fit every API or framework integration. Its initialization happens when the enum class is initialized, not on each call to an accessor.

## 6. Which implementation should you choose?

| Approach | Lazy? | Thread-safe? | Main consideration |
| --- | --- | --- | --- |
| Basic lazy check | Yes | No | Unsafe with concurrent callers. |
| Eager static field | No (created at class initialization) | Yes | Best when creation is cheap and always needed. |
| Synchronized accessor | Yes | Yes | Simple, but synchronizes every call. |
| Double-checked locking | Yes | Yes, with `volatile` | More complex; usually unnecessary. |
| Holder idiom | Yes | Yes | Strong default choice for lazy Java Singleton. |
| Enum | On enum class initialization | Yes | Strong serialization/reflection guarantees. |

Do not choose based on cleverness. Choose the simplest approach that satisfies initialization, lifecycle, and framework requirements.

## 7. Real-world considerations

### A. Singleton does not mean distributed singleton

A Java Singleton normally gives one instance per defining class loader. In a deployment with four application replicas, each JVM can have its own instance:

```text
Replica A / JVM -> Singleton A
Replica B / JVM -> Singleton B
Replica C / JVM -> Singleton C
Replica D / JVM -> Singleton D
```

If a requirement truly needs one coordinator across multiple processes or machines, use an appropriate distributed mechanism such as a database constraint, distributed lock, leader election, or dedicated coordination service. A local Singleton cannot provide that guarantee.

### B. Singleton does not automatically make mutable state thread-safe

The instance may be safely created once, while its fields are still accessed concurrently.

For example, this is not automatically safe:

```java
public class Counter {
    private int value;

    public void increment() {
        value++; // not an atomic operation
    }
}
```

If a Singleton stores mutable shared state, protect that state with appropriate synchronization, locks, atomic classes, or concurrent data structures. Prefer immutable state when possible.

### C. Singleton is not the same as a static utility class

A static utility class groups static functions and normally has no instance. A Singleton is an object: it can implement interfaces, be passed to other objects, and participate in dependency injection. Both can create global access patterns, so use them deliberately.

### D. Singleton is not the same as a Spring singleton bean

In Spring, the default bean scope is `singleton`, which means **one bean instance per bean definition per Spring IoC container / `ApplicationContext`**. It does not necessarily mean one instance across the whole JVM, and separate application contexts can have separate instances.

In Spring applications, prefer constructor injection and let the container manage the lifecycle:

```java
@Service
public class PricingService {
    public BigDecimal calculatePrice() {
        return new BigDecimal("19.99");
    }
}
```

Other services should receive `PricingService` through constructor injection rather than calling a manually implemented `getInstance()` method. Spring's default singleton scope already supplies the shared bean within that context.

### E. Do not make a database connection itself a Singleton

A single JDBC connection shared by every request is usually a bad design: concurrent operations can interfere, and one failure can affect the whole application. Use a **connection pool** (for example, a pool managed by the framework) and borrow a connection for each unit of work. The pool may be a single application-managed bean; individual connections are not shared as one global connection.

## 8. Advantages and disadvantages

| Advantages | Disadvantages |
| --- | --- |
| Controls instance creation. | Introduces global access and hidden dependencies. |
| Provides a consistent shared instance within its scope. | Can make unit tests harder because state is shared. |
| Can avoid repeated initialization of expensive shared objects. | Mutable shared state creates concurrency risks. |
| Can be simple to use for genuinely application-wide services. | Does not coordinate instances across JVMs or machines. |
| Can ensure a single lifecycle owner in a defined scope. | Can encourage tight coupling and make replacement harder. |

A Singleton is not automatically an improvement over dependency injection. Global state can make dependencies less visible and tests less isolated.

## 9. Singleton and the other creational patterns

| Pattern | Main question it answers |
| --- | --- |
| Factory Method | Which concrete product should a creator instantiate? |
| Abstract Factory | Which compatible family of related products should be created? |
| Builder | How should a complex object be assembled step by step? |
| Prototype | Can a new object be made by copying an existing one? |
| Singleton | How can a class control access to one instance in a defined scope? |

Singleton is about **instance control and access**, not about choosing among product types or assembling a complex object.

## 10. Common mistakes to avoid

1. **Using an unsynchronized lazy accessor:** Two threads can create two instances.
2. **Using double-checked locking without `volatile`:** This is not safe under the Java Memory Model.
3. **Assuming Singleton means one per cluster:** It usually means one per class loader, not one across machines.
4. **Putting mutable global state inside it without synchronization:** Safe initialization does not make later operations thread-safe.
5. **Using it for every shared service:** Dependency injection is often a more testable and flexible solution.
6. **Sharing one database connection:** Use a connection pool instead.
7. **Ignoring test isolation:** Shared state can leak from one test to another; provide explicit reset seams only when appropriate, or prefer injected dependencies.

## 11. Interview questions and answers

### Q1. What is the Singleton Pattern?

A creational pattern that restricts a class to one instance within a defined scope and provides a shared access point to it.

### Q2. How do you make a Singleton thread-safe in Java?

Options include eager static initialization, a synchronized accessor, the initialization-on-demand holder idiom, a correctly implemented double-checked lock using `volatile`, or an enum Singleton.

### Q3. Why is the holder idiom thread-safe?

Because JVM class initialization is synchronized and occurs once per class loader. The nested holder is initialized only when first actively used.

### Q4. Why is `volatile` required for double-checked locking?

It provides visibility and ordering guarantees so another thread cannot observe a reference published before the object is safely initialized.

### Q5. Is Singleton lazy or eager?

It depends on the implementation. A static field is initialized when its class is initialized; the holder idiom defers initialization until the nested holder is first used.

### Q6. Is Singleton thread-safe just because only one instance exists?

No. Thread-safe construction and thread-safe access to mutable fields are separate concerns.

### Q7. Is a Spring singleton bean the same as the GoF Singleton pattern?

Not exactly. Spring manages one bean instance per bean definition per application context. The GoF pattern makes the class itself control its instance and expose a static access point.

### Q8. Can a Java Singleton be broken by serialization or reflection?

An ordinary class-based Singleton needs care: deserialization can create another instance unless it uses protections such as `readResolve()`, and reflection may bypass a private constructor in some circumstances. Enum Singleton provides stronger built-in protection for these cases.

### Q9. Does Singleton work across multiple servers?

No. Each process or class loader can have its own instance. Cross-process coordination requires a distributed design.

### Q10. What are the main disadvantages of Singleton?

Global state, hidden dependencies, shared mutable-state concurrency risks, and harder testing and substitution.

## 12. Quick revision

- **Definition:** One controlled instance within a defined scope, with a shared access point.
- **Core ingredients:** Private constructor, private static instance, public static accessor.
- **Simple thread-safe options:** Eager initialization, holder idiom, or enum.
- **Best lazy Java default:** Initialization-on-demand holder idiom.
- **Double-checked locking:** Requires `volatile`; use only when justified.
- **Critical distinction:** One instance per class loader is not one instance across a distributed system.
- **Spring:** Prefer constructor injection and Spring-managed bean scope over manually implemented Singleton classes.
- **Main warning:** Singleton initialization does not make mutable state thread-safe.

## 13. Runnable example: holder idiom

Save the following as `Main.java` and run it with Java 17 or later (the code also works on earlier Java versions that support the syntax used):

```java
final class AppConfig {
    private AppConfig() {
        System.out.println("AppConfig initialized");
    }

    private static class Holder {
        private static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }

    public void showEnvironment() {
        System.out.println("Environment: production");
    }
}

public class Main {
    public static void main(String[] args) {
        AppConfig first = AppConfig.getInstance();
        AppConfig second = AppConfig.getInstance();

        System.out.println(first == second); // true: same reference
        first.showEnvironment();
    }
}
```

Expected output:

```text
AppConfig initialized
true
Environment: production
```

The initialization message appears once, and both variables refer to the same instance.

---

**Final takeaway:** Use Singleton only when one shared instance is a genuine lifecycle requirement. In modern Java and Spring applications, dependency injection often provides the same shared lifecycle with fewer global-state and testing problems.
