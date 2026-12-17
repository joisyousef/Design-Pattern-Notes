# Adapter Design Pattern

The **Adapter** is a structural design pattern. It allows objects with incompatible interfaces to work together by translating the interface one object exposes into the interface the client expects.

In simple terms: **the client speaks one interface; the adapter translates it into the interface an existing class understands.**

## 1. The problem Adapter solves

Imagine your checkout application already uses this contract:

```java
interface PaymentProcessor {
    void pay(BigDecimal amountInDollars);
}
```

Your checkout code depends on `PaymentProcessor`. Later, the company integrates an older payment SDK. Its API looks different:

```java
class LegacyPaymentGateway {
    public void makePaymentInCents(long amountInCents) {
        System.out.println("Charged " + amountInCents + " cents");
    }
}
```

The two APIs are incompatible:

- The application expects `pay(...)`; the legacy SDK exposes `makePaymentInCents(...)`.
- The application uses dollars; the legacy SDK expects cents.
- You may not own the legacy class, so changing its API is not an option.

Without an adapter, application code becomes coupled to the SDK and may spread conversion logic throughout the codebase. An Adapter puts that translation in one place.

## 2. Structure and participants

| Participant | Responsibility |
|---|---|
| **Target** | The interface the client already expects. |
| **Client** | Uses the Target interface; it should not need to know about the Adaptee. |
| **Adaptee** | The existing or third-party class whose interface does not match. |
| **Adapter** | Implements the Target and delegates to the Adaptee after translating calls or data. |

Typical object-adapter structure:

```text
Client
  |
  | uses
  v
Target (PaymentProcessor)
  ^
  | implements
Adapter (LegacyPaymentAdapter) ---- has-a ----> Adaptee (LegacyPaymentGateway)
                                                  makePaymentInCents(...)
```

The adapter uses **composition**: it holds a reference to the adaptee and delegates work to it.

## 3. Java implementation: object adapter

The following example is self-contained. Save it as `AdapterDemo.java` and run it with Java 17 or later.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

// Target: the interface our application expects.
interface PaymentProcessor {
    void pay(BigDecimal amountInDollars);
}

// Adaptee: an existing API with an incompatible interface.
// Imagine this class comes from a third-party or legacy library.
class LegacyPaymentGateway {
    public void makePaymentInCents(long amountInCents) {
        System.out.println("Legacy gateway charged " + amountInCents + " cents");
    }
}

// Adapter: makes the Adaptee usable through the Target interface.
class LegacyPaymentAdapter implements PaymentProcessor {
    private final LegacyPaymentGateway legacyGateway;

    public LegacyPaymentAdapter(LegacyPaymentGateway legacyGateway) {
        this.legacyGateway = legacyGateway;
    }

    @Override
    public void pay(BigDecimal amountInDollars) {
        if (amountInDollars == null || amountInDollars.signum() <= 0) {
            throw new IllegalArgumentException("Amount must be greater than zero");
        }

        // Convert dollars to cents without silently rounding fractional cents.
        final long amountInCents;
        try {
            amountInCents = amountInDollars
                    .movePointRight(2)
                    .setScale(0, RoundingMode.UNNECESSARY)
                    .longValueExact();
        } catch (ArithmeticException ex) {
            throw new IllegalArgumentException(
                    "Amount cannot contain fractions of a cent", ex);
        }

        // Translate the Target call into the Adaptee's API.
        legacyGateway.makePaymentInCents(amountInCents);
    }
}

// Client: depends only on the Target interface.
class CheckoutService {
    private final PaymentProcessor paymentProcessor;

    public CheckoutService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }

    public void checkout(BigDecimal total) {
        paymentProcessor.pay(total);
    }
}

public class AdapterDemo {
    public static void main(String[] args) {
        LegacyPaymentGateway legacyGateway = new LegacyPaymentGateway();
        PaymentProcessor processor = new LegacyPaymentAdapter(legacyGateway);

        CheckoutService checkout = new CheckoutService(processor);
        checkout.checkout(new BigDecimal("19.99"));
    }
}
```

Output:

```text
Legacy gateway charged 1999 cents
```

### Follow the call

1. `CheckoutService` calls `paymentProcessor.pay(19.99)`.
2. The runtime object is `LegacyPaymentAdapter`, which implements `PaymentProcessor`.
3. The adapter validates and converts dollars into cents.
4. The adapter calls `legacyGateway.makePaymentInCents(1999)`.
5. The legacy gateway performs the operation.

The checkout service never needs to know that a legacy gateway exists.

### Why does the client use the interface?

This is the key design decision:

```java
private final PaymentProcessor paymentProcessor;
```

The client depends on the **Target abstraction**, not `LegacyPaymentGateway` or `LegacyPaymentAdapter`. You can replace the adapter with another `PaymentProcessor` implementation without rewriting checkout logic.

## 4. Object Adapter vs. Class Adapter

There are two commonly discussed forms:

### Object Adapter (composition)

- Implements the Target interface.
- Holds an instance of the Adaptee.
- Delegates calls to that instance after translating them.
- Can adapt an existing instance and is generally flexible.

This is the approach used in the Java example above and is usually preferred in Java.

### Class Adapter (inheritance)

A class adapter inherits from the Adaptee and implements the Target:

```java
// Illustrative only: this requires the Adaptee to be non-final
// and accessible to subclassing.
class LegacyPaymentClassAdapter
        extends LegacyPaymentGateway
        implements PaymentProcessor {

    @Override
    public void pay(BigDecimal amountInDollars) {
        long cents = amountInDollars
                .movePointRight(2)
                .longValueExact();
        makePaymentInCents(cents);
    }
}
```

This approach is more constrained: it binds the adapter to a particular Adaptee class and cannot extend another class. Java classes have single inheritance, so the **object adapter is generally the practical choice**.

## 5. When should you use Adapter?

Use it when an existing class or external service provides useful functionality, but its interface does not match the interface your application needs.

Common scenarios:

1. **Third-party SDK integration:** adapt a vendor's API to an interface owned by your application.
2. **Legacy-system integration:** keep old code working while new application code uses a cleaner contract.
3. **Replacing infrastructure:** introduce an adapter around an old implementation, then swap in a new implementation behind the same Target interface.
4. **Data and protocol translation:** translate method names, parameter shapes, units, formats, or response types at an integration boundary.

A useful backend practice is to define an interface your application owns, then put vendor-specific code inside an adapter. This reduces the impact of vendor changes and makes the integration easier to test.

## 6. Adapter with Dependency Injection (Spring-style design)

The same design works well with dependency injection. The service depends on the Target, and configuration supplies the adapter:

```java
public interface PaymentProcessor {
    void pay(BigDecimal amount);
}

@Service
public class CheckoutService {
    private final PaymentProcessor paymentProcessor;

    public CheckoutService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}

@Component
public class LegacyPaymentAdapter implements PaymentProcessor {
    private final LegacyPaymentGateway gateway;

    public LegacyPaymentAdapter(LegacyPaymentGateway gateway) {
        this.gateway = gateway;
    }

    @Override
    public void pay(BigDecimal amount) {
        // Validate and translate the application's request,
        // then delegate to the legacy gateway.
    }
}
```

This is a design sketch: register or construct `LegacyPaymentGateway` as a Spring bean using the appropriate SDK configuration. If there are multiple `PaymentProcessor` implementations, select the intended one with `@Qualifier` or a configuration/profile choice.

## 7. Production considerations

An adapter should do more than rename a method when the two interfaces have different semantics. It is the boundary where you deliberately handle those differences.

- **Validation:** reject values the Adaptee cannot represent.
- **Units and formats:** convert cents/dollars, dates, time zones, identifiers, or DTO shapes carefully.
- **Errors:** translate vendor-specific exceptions into application-level exceptions where appropriate; preserve the original cause.
- **Timeouts and retries:** define these deliberately. An adapter should not blindly retry a non-idempotent payment operation.
- **Observability:** log useful context and expose metrics without leaking secrets or sensitive payment data.
- **Resource lifecycle:** make ownership of HTTP clients, SDK clients, and connections clear. Do not create expensive clients for every call unless intended.
- **Testing:** unit-test conversions, validation, error mapping, and delegation. Mock the Adaptee or its port where appropriate.
- **Avoid leaking vendor types:** keep third-party classes and exceptions from spreading into core business logic where possible.

An adapter does not automatically make an integration reliable. It provides a clean translation boundary; resilience, security, and lifecycle policies still need to be designed.

## 8. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Reuses existing or third-party code | Adds another class and layer of indirection |
| Keeps incompatible APIs out of client code | Translation can become complex when semantics differ greatly |
| Reduces coupling to vendor or legacy interfaces | A poorly designed adapter can leak vendor-specific details |
| Makes replacements and tests easier | Does not fix limitations in the underlying Adaptee |

## 9. Adapter vs. other structural patterns

These patterns can all wrap objects, but their **intent** is different.

| Pattern | Main intent | Example |
|---|---|---|
| **Adapter** | Make an incompatible interface usable through the interface the client expects. | Convert a legacy payment API into `PaymentProcessor`. |
| **Facade** | Provide a simpler, unified interface to a complex subsystem. | Offer `placeOrder()` that coordinates inventory, payment, and shipping. |
| **Decorator** | Add responsibilities while keeping the same interface. | Add caching or logging around a repository. |
| **Proxy** | Control access to another object. | Add lazy loading, access checks, or remote access. |
| **Bridge** | Separate an abstraction from its implementation so both can vary independently. | Keep notification types separate from delivery channels. |

**Interview shortcut:** Adapter changes the interface; Facade simplifies an interface; Decorator adds behavior; Proxy controls access.

## 10. Common mistakes

- **Putting conversion logic in every client:** this duplicates integration concerns. Put translation in the adapter.
- **Making the client depend on the Adaptee:** this defeats the purpose. Depend on the Target interface.
- **Confusing Adapter with Facade:** an adapter matches an expected interface; a facade provides a simpler one.
- **Ignoring semantic differences:** changing method names is not enough when units, error meanings, or transaction behavior differ.
- **Building an adapter for no reason:** if the client and dependency already have a clean compatible interface, a wrapper may add needless complexity.

## 11. Interview questions

### Q1. What problem does Adapter solve?

It allows classes with incompatible interfaces to collaborate by translating the interface of an existing class into the interface expected by the client.

### Q2. What are Target, Adaptee, and Adapter?

Target is the expected interface, Adaptee is the existing incompatible component, and Adapter implements Target while delegating to Adaptee.

### Q3. Why is composition commonly preferred over inheritance for Adapter in Java?

Composition lets the adapter wrap an existing Adaptee instance, avoids dependence on subclassing, and works around Java's single class inheritance.

### Q4. Does Adapter modify the Adaptee?

Usually not. It wraps or extends the Adaptee and translates calls without requiring changes to the original class. This is especially useful for third-party or legacy code.

### Q5. What is the difference between Adapter and Facade?

Adapter makes an interface compatible with what a client expects. Facade gives a simpler interface to a complex subsystem. Adapter is about compatibility; Facade is about simplification.

### Q6. Can an adapter translate data as well as method calls?

Yes. It can map request and response objects, units, formats, identifiers, and exceptions, as long as the translation preserves the intended semantics.

### Q7. Does using Adapter guarantee that the integration is reliable?

No. It isolates interface translation. Timeouts, retries, idempotency, security, error handling, and observability still need to be addressed.

## 12. Quick revision

- **Category:** Structural pattern.
- **Intent:** Make incompatible interfaces work together.
- **Target:** What the client expects.
- **Adaptee:** The existing class with the incompatible API.
- **Adapter:** Implements Target and delegates to Adaptee after translating the request.
- **Preferred Java approach:** Object Adapter using composition.
- **Remember:** The client should depend on the Target interface, not the vendor or legacy class.

**One sentence to remember:** Adapter is a translation layer that lets your code use an existing component through the interface your application expects.
