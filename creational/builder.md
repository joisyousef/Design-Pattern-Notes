# Builder Pattern

> **Category:** Creational design pattern  
> **Main idea:** Construct a complex object step by step, separating the construction process from the final object.

## 1. The problem

Imagine you are creating a report with these properties:

- Required: title.
- Optional: output format, page size, charts, header, footer.
- Repeated: one or more report sections.

A constructor with many parameters quickly becomes difficult to read:

```java
Report report = new Report("Monthly Sales", "PDF", 20, true,
                           sections, true, false);
```

Questions immediately arise:

- Which boolean represents charts?
- Which number is the page size?
- Which arguments are optional?
- What if a new property is added?

One workaround is to create many overloaded constructors. This can lead to the **telescoping constructor anti-pattern**: a growing chain of constructors with different combinations of parameters.

## The idea in one picture

You do not hand a sandwich shop nine ingredients in a fixed order. You say what you want, one item at a time, and take the finished sandwich at the end.

```mermaid
classDiagram
    class HttpRequestBuilder {
        -url String
        -method String
        -timeoutSeconds int
        +method(String) HttpRequestBuilder
        +header(String, String) HttpRequestBuilder
        +timeout(int) HttpRequestBuilder
        +build() HttpRequest
    }
    class HttpRequest {
        <<immutable>>
    }
    HttpRequestBuilder ..> HttpRequest : build()
```

## 2. Definition

**Builder is a creational design pattern that separates the construction of a complex object from its representation, allowing the object to be built step by step.**

The client configures the object through meaningful steps and then calls `build()` to obtain the finished product.

Builder is particularly useful when an object has many optional properties, validation rules, or a multi-step construction process.

## 3. Two forms of Builder you should recognize

There are two related styles you will encounter in Java:

1. **Classic GoF Builder:** Uses a Builder interface, Concrete Builders, and often a Director that controls the construction sequence. Different builders may produce different product types or representations.
2. **Common fluent Builder:** Often a nested `static` class with chained methods and a `build()` method. This is widely used in modern Java APIs. It may not have a separate Builder interface or Director, but it applies the same construction idea.

The next section implements the common fluent style because it is practical in day-to-day Java development. The classic GoF structure is explained afterward.

## 4. Java example: immutable Report with a fluent Builder

Save the following as `BuilderPatternDemo.java` and run it with Java 17 or later.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

final class Report {
    private final String title;
    private final String format;
    private final int pageSize;
    private final boolean includeCharts;
    private final List<String> sections;

    // Only the Builder can create a Report.
    private Report(Builder builder) {
        this.title = builder.title;
        this.format = builder.format;
        this.pageSize = builder.pageSize;
        this.includeCharts = builder.includeCharts;

        // Defensive copy: the Report does not share the Builder's mutable list.
        this.sections = List.copyOf(builder.sections);
    }

    public void print() {
        System.out.println("Title: " + title);
        System.out.println("Format: " + format);
        System.out.println("Page size: " + pageSize);
        System.out.println("Include charts: " + includeCharts);
        System.out.println("Sections: " + sections);
    }

    public static class Builder {
        // Required property
        private final String title;

        // Optional properties with defaults
        private String format = "PDF";
        private int pageSize = 20;
        private boolean includeCharts = false;
        private final List<String> sections = new ArrayList<>();

        public Builder(String title) {
            if (title == null || title.isBlank()) {
                throw new IllegalArgumentException("Title is required");
            }
            this.title = title;
        }

        public Builder format(String format) {
            if (format == null || format.isBlank()) {
                throw new IllegalArgumentException("Format is required");
            }
            this.format = format;
            return this;
        }

        public Builder pageSize(int pageSize) {
            if (pageSize <= 0) {
                throw new IllegalArgumentException("Page size must be positive");
            }
            this.pageSize = pageSize;
            return this;
        }

        public Builder includeCharts(boolean includeCharts) {
            this.includeCharts = includeCharts;
            return this;
        }

        public Builder addSection(String section) {
            if (section == null || section.isBlank()) {
                throw new IllegalArgumentException("Section cannot be blank");
            }
            this.sections.add(section);
            return this;
        }

        public Report build() {
            if (sections.isEmpty()) {
                throw new IllegalStateException("A report needs at least one section");
            }
            return new Report(this);
        }
    }
}

public class BuilderPatternDemo {
    public static void main(String[] args) {
        Report report = new Report.Builder("Monthly Sales")
                .format("HTML")
                .pageSize(50)
                .includeCharts(true)
                .addSection("Revenue")
                .addSection("Customers")
                .build();

        report.print();
    }
}
```

**Expected output:**

```text
Title: Monthly Sales
Format: HTML
Page size: 50
Include charts: true
Sections: [Revenue, Customers]
```

### Understand the important parts

**Required parameters** are supplied when the Builder is created:

```java
new Report.Builder("Monthly Sales")
```

This makes it impossible to start building a report without providing its title.

**Optional parameters** are configured through clearly named methods:

```java
.format("HTML")
.pageSize(50)
.includeCharts(true)
```

The methods return `this`, which enables **method chaining** and creates a **fluent API**.

**The `build()` method** validates the complete configuration and creates the final object:

```java
.build()
```

**The Product constructor is private**, so callers cannot bypass the Builder. The `Report` is immutable: its fields are `final`, it exposes no setters, and its list is defensively copied using `List.copyOf()`.

## 5. What is the Director in the classic GoF Builder?

The classic GoF structure has these participants:

| Participant | Responsibility |
|---|---|
| **Product** | The resulting complex object. |
| **Builder** | Declares the construction steps. |
| **Concrete Builder** | Implements the steps and creates a particular representation or product. |
| **Director** | Defines the order in which construction steps are called. |
| **Client** | Chooses a builder and uses the result. |

A Director is useful when the same construction sequence should be reused. For example, a Director might define `buildGamingComputer()` and `buildOfficeComputer()` and invoke the appropriate steps on a supplied `ComputerBuilder`.

Illustrative classic structure:

```java
interface ComputerBuilder {
    void installCpu();
    void installMemory();
    void installStorage();
    Computer getResult();
}

class GamingComputerBuilder implements ComputerBuilder {
    // Each method installs gaming-oriented components.
    // getResult() returns the completed gaming computer.
}

class OfficeComputerBuilder implements ComputerBuilder {
    // Each method installs office-oriented components.
    // getResult() returns the completed office computer.
}

class ComputerDirector {
    public Computer construct(ComputerBuilder builder) {
        builder.installCpu();
        builder.installMemory();
        builder.installStorage();
        return builder.getResult();
    }
}
```

This is a structural illustration; a real implementation would provide the fields and component-building logic in each concrete builder.

The Director controls **the order of steps**, not the low-level details of each step. The Client supplies the chosen builder, either when creating the Director or when calling the construction method.

### Is the Director mandatory?

No. The classic GoF pattern includes a Director, but many practical fluent Builder APIs omit it. If clients already know which steps to call and in which order, a separate Director may add no value.

Also, classic GoF Concrete Builders do not have to return products from one shared class hierarchy. Different builders can produce different representations or even different product types, depending on the design.

## 6. When should you use Builder?

Use it when:

- A class has many optional constructor parameters.
- Constructor overloads are becoming difficult to understand or maintain.
- Construction requires multiple steps or conditional configuration.
- You want to validate the complete configuration before creating the final object.
- You want the final product to be immutable even though construction is configurable.
- You need reusable construction recipes, where a Director can be useful.

Common examples include HTTP requests, configuration objects, complex test fixtures, reports, query definitions, and messages.

### When not to use it

For a small object with one or two obvious required fields, a normal constructor or static factory method is usually simpler. A Builder adds another object and more code, so use it when the construction complexity justifies that cost.

## 7. Benefits and trade-offs

**Benefits**

- Makes object creation readable and self-documenting.
- Handles optional parameters without telescoping constructors.
- Centralizes validation and construction rules.
- Can produce immutable objects.
- Can reuse construction sequences through a Director.
- Separates construction steps from the final representation.

**Trade-offs**

- Adds Builder code and usually an additional object allocation.
- Can be unnecessary for simple objects.
- A mutable Builder is generally not thread-safe.
- Validation rules must be kept in sync with the Product's invariants.

## 8. Production considerations and common pitfalls

1. **Validate required and optional values.** Reject invalid values either in the setter-like Builder methods or in `build()`. Put cross-field validation in `build()` when it depends on the complete configuration.
2. **Protect mutable data.** Copy mutable collections into the final Product. `List.copyOf()` creates an unmodifiable copy, but if the list elements themselves are mutable, it is only a shallow copy.
3. **Do not share a mutable Builder between threads.** Create a fresh Builder for each construction operation unless it is explicitly designed for concurrency.
4. **Decide whether a Builder can be reused.** Many builders remain mutable after `build()`. Reusing one can accidentally carry previous values into the next object. A safe default is to create a new Builder per product.
5. **Do not expose a mutable internal collection.** The Product should not return a mutable reference to internal state.
6. **Keep defaults explicit.** Document meaningful defaults so callers know what happens when they omit a configuration step.
7. **Avoid ambiguous boolean parameters.** A fluent method such as `.includeCharts(true)` is clearer than a constructor argument such as `true`.

## 9. Important distinctions

### Builder vs. Factory Method

- **Factory Method:** Which concrete product should be created? A creator subclass decides.
- **Builder:** How should this complex object be assembled? The client or Director supplies construction steps.

### Builder vs. Abstract Factory

- **Builder:** Focuses on assembling one complex product, possibly in stages.
- **Abstract Factory:** Focuses on creating a family of related products.

### Builder vs. telescoping constructors

- **Telescoping constructors:** Several overloaded constructors represent different combinations of parameters.
- **Builder:** Named methods make each optional choice explicit and avoid long parameter lists.

See [Factory Method](factory-method.md) and [Abstract Factory](abstract-factory.md).

## 10. Real-world Java example: `HttpRequest`

Java's standard HTTP client API provides a familiar Builder-style interface:

```java
import java.net.URI;
import java.net.http.HttpRequest;
import java.time.Duration;

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.example.com/users"))
        .timeout(Duration.ofSeconds(10))
        .header("Accept", "application/json")
        .GET()
        .build();
```

The request is configured through named steps and finalized with `build()`. This is the common fluent Builder style; it does not require you to create a separate Director.

## 11. Interview questions

**Q1. What problem does Builder solve?**  
It makes complex object construction easier to read and maintain, especially when there are many optional parameters or several construction steps.

**Q2. What is the telescoping constructor anti-pattern?**  
A set of overloaded constructors with increasing combinations of parameters. It becomes hard to read, call, and maintain as the number of options grows.

**Q3. Why do Builder methods return `this`?**  
To allow method chaining and provide a fluent API.

**Q4. Why is `build()` useful?**  
It provides one finalization point where the Builder can validate the complete configuration and create the Product.

**Q5. Is the Director mandatory?**  
No. It is part of the classic GoF structure, but many modern fluent Builder implementations omit it.

**Q6. Can Builder help create immutable objects?**  
Yes. The Builder can be mutable during construction while the resulting Product uses final fields, no setters, and defensive copies of mutable state.

**Q7. Is a Builder thread-safe?**  
Usually not if it has mutable fields. Use a separate Builder per construction operation, or provide explicit synchronization/immutability if sharing is required.

**Q8. When would you avoid Builder?**  
When an object is simple and a normal constructor or static factory method is already clear.

## 12. Quick revision

Remember this sentence:

> **Builder separates the step-by-step construction of a complex object from the final object that gets returned.**

- Product = final object.
- Builder = construction API or contract.
- Concrete Builder = performs the construction steps.
- Director = optionally controls a reusable sequence of steps in the classic GoF form.
- Client = configures the Builder and obtains the result.
- `build()` = validates/finalizes and returns the Product.

---

**Related notes:** [Factory Method](factory-method.md) delegates product selection to creator subclasses; [Abstract Factory](abstract-factory.md) creates families of related products.
