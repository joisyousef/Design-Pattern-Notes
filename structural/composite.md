# Composite Design Pattern

Composite is a **structural design pattern** used to represent part-whole hierarchies. It lets clients treat an individual object and a group of objects through the same interface.

## 1. What problem does it solve?

Imagine an application that works with a file system. A file is an individual object, while a directory can contain files and other directories.

Without Composite, client code may need to check the object's type every time it performs an operation:

```java
if (node instanceof File) {
    // Calculate this file's size.
} else if (node instanceof Directory) {
    // Calculate the directory's size by visiting its children.
}
```

As more kinds of nodes are added, these conditionals spread through the application.

Composite gives both individual objects and containers a common interface. A file calculates its own size; a directory calculates its size by asking its children. The client simply calls `size()` without knowing which kind of node it has.

**Key idea:** Compose objects into tree structures and let clients use individual objects and groups uniformly.

## 2. Main components

| Component | Responsibility |
|---|---|
| **Component** | Common interface for both individual objects and groups. |
| **Leaf** | An individual object. It has no children and implements the operation itself. |
| **Composite** | A container that stores child Components and delegates operations to them, often recursively. |
| **Client** | Uses the Component interface and does not need to distinguish leaves from composites for common operations. |

Typical structure:

```text
                 Component
                /         \
             Leaf       Composite
                       /    |    \
                    Leaf  Leaf  Composite
                                  /   \
                                Leaf  Leaf
```

The tree can contain composites inside other composites. That recursive structure is what makes the pattern useful.

## 3. Java example: a file system

We'll model files and directories. Both support `name()`, `size()`, and `print()`. A file is a Leaf; a directory is a Composite.

### Step 1: Define the Component

```java
interface FileSystemNode {
    String name();
    long size();
    void print(String indentation);
}
```

These are operations that make sense for both a file and a directory.

### Step 2: Implement the Leaf

```java
final class File implements FileSystemNode {
    private final String name;
    private final long sizeInBytes;

    File(String name, long sizeInBytes) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("File name is required");
        }
        if (sizeInBytes < 0) {
            throw new IllegalArgumentException("File size cannot be negative");
        }
        this.name = name;
        this.sizeInBytes = sizeInBytes;
    }

    @Override
    public String name() {
        return name;
    }

    @Override
    public long size() {
        return sizeInBytes;
    }

    @Override
    public void print(String indentation) {
        System.out.println(indentation + "File: " + name
                + " (" + sizeInBytes + " bytes)");
    }
}
```

A file has no children. It knows how to perform the operations on itself.

### Step 3: Implement the Composite

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

final class Directory implements FileSystemNode {
    private final String name;
    private final List<FileSystemNode> children = new ArrayList<>();

    Directory(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Directory name is required");
        }
        this.name = name;
    }

    public void add(FileSystemNode child) {
        children.add(Objects.requireNonNull(child, "child cannot be null"));
    }

    public boolean remove(FileSystemNode child) {
        return children.remove(child);
    }

    @Override
    public String name() {
        return name;
    }

    @Override
    public long size() {
        long total = 0;
        for (FileSystemNode child : children) {
            total = Math.addExact(total, child.size());
        }
        return total;
    }

    @Override
    public void print(String indentation) {
        System.out.println(indentation + "Directory: " + name
                + " (" + size() + " bytes)");

        for (FileSystemNode child : children) {
            child.print(indentation + "  ");
        }
    }
}
```

Important details:

- `Directory` stores `FileSystemNode`, not just `File`. Therefore it can contain files **and other directories**.
- `size()` delegates to each child. If a child is another directory, that directory recursively calculates its own size.
- `print()` uses the same recursive delegation to print the whole tree.
- `add()` and `remove()` are container operations, so they belong to `Directory`, not the common Component interface in this example.

### Step 4: Client code

```java
public class CompositeDemo {
    public static void main(String[] args) {
        Directory root = new Directory("root");
        Directory documents = new Directory("documents");
        Directory photos = new Directory("photos");

        File resume = new File("resume.pdf", 120_000);
        File notes = new File("notes.txt", 8_000);
        File portrait = new File("portrait.jpg", 450_000);

        documents.add(resume);
        documents.add(notes);
        photos.add(portrait);

        root.add(documents);
        root.add(photos);
        root.add(new File("readme.md", 2_000));

        // The client uses the Component interface for every node.
        FileSystemNode selectedNode = documents;
        System.out.println(selectedNode.name() + " size: "
                + selectedNode.size() + " bytes");

        System.out.println("\nFull tree:");
        root.print("");
    }
}
```

Example output:

```text
documents size: 128000 bytes

Full tree:
Directory: root (580000 bytes)
  Directory: documents (128000 bytes)
    File: resume.pdf (120000 bytes)
    File: notes.txt (8000 bytes)
  Directory: photos (450000 bytes)
    File: portrait.jpg (450000 bytes)
  File: readme.md (2000 bytes)
```

The client can call `size()` on either a `File` or a `Directory`. It does not need an `if` statement to decide how to calculate the result.

## Complete runnable example

The previous sections explain each class separately. Here they are combined into one file. Save it as `CompositeDemo.java`, then run `javac CompositeDemo.java` and `java CompositeDemo`.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

interface FileSystemNode {
    String name();
    long size();
    void print(String indentation);
}

final class File implements FileSystemNode {
    private final String name;
    private final long sizeInBytes;

    File(String name, long sizeInBytes) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("File name is required");
        }
        if (sizeInBytes < 0) {
            throw new IllegalArgumentException("File size cannot be negative");
        }
        this.name = name;
        this.sizeInBytes = sizeInBytes;
    }

    @Override
    public String name() {
        return name;
    }

    @Override
    public long size() {
        return sizeInBytes;
    }

    @Override
    public void print(String indentation) {
        System.out.println(indentation + "File: " + name
                + " (" + sizeInBytes + " bytes)");
    }
}


final class Directory implements FileSystemNode {
    private final String name;
    private final List<FileSystemNode> children = new ArrayList<>();

    Directory(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Directory name is required");
        }
        this.name = name;
    }

    public void add(FileSystemNode child) {
        children.add(Objects.requireNonNull(child, "child cannot be null"));
    }

    public boolean remove(FileSystemNode child) {
        return children.remove(child);
    }

    @Override
    public String name() {
        return name;
    }

    @Override
    public long size() {
        long total = 0;
        for (FileSystemNode child : children) {
            total = Math.addExact(total, child.size());
        }
        return total;
    }

    @Override
    public void print(String indentation) {
        System.out.println(indentation + "Directory: " + name
                + " (" + size() + " bytes)");

        for (FileSystemNode child : children) {
            child.print(indentation + "  ");
        }
    }
}

public class CompositeDemo {
    public static void main(String[] args) {
        Directory root = new Directory("root");
        Directory documents = new Directory("documents");
        Directory photos = new Directory("photos");

        File resume = new File("resume.pdf", 120_000);
        File notes = new File("notes.txt", 8_000);
        File portrait = new File("portrait.jpg", 450_000);

        documents.add(resume);
        documents.add(notes);
        photos.add(portrait);

        root.add(documents);
        root.add(photos);
        root.add(new File("readme.md", 2_000));

        // The client uses the Component interface for every node.
        FileSystemNode selectedNode = documents;
        System.out.println(selectedNode.name() + " size: "
                + selectedNode.size() + " bytes");

        System.out.println("\nFull tree:");
        root.print("");
    }
}
```

## 4. Follow the recursive call

When the client calls:

```java
root.size();
```

The calls flow like this:

```text
root.size()
  ├── documents.size()
  │     ├── resume.pdf.size()  → 120000
  │     └── notes.txt.size()   →   8000
  │
  ├── photos.size()
  │     └── portrait.jpg.size() → 450000
  │
  └── readme.md.size()         →   2000

Total: 580000 bytes
```

A Leaf returns its own value. A Composite combines the results from its children. This recursive delegation is the central mechanism of Composite.

## 5. When should you use Composite?

Use it when your domain naturally contains **part-whole hierarchies** and you want the same operation to work on a single item or a group.

### A. File systems

- File = Leaf.
- Directory = Composite.
- Operations = calculate total size, search, list, delete, or apply permissions recursively.

### B. Organization structures

- Employee = Component or Leaf.
- Department / manager = Composite containing employees or sub-departments.
- Operations = calculate headcount, payroll totals, or display reporting structures.

### C. User interfaces

- Text label or button = Leaf.
- Panel or form = Composite containing UI components.
- Operations = render, layout, enable/disable, or handle events recursively.

### D. Orders and product bundles

- Individual order item = Leaf.
- Bundle = Composite containing items or other bundles.
- Operation = calculate a total price. The business rules must define how discounts, tax, and bundle pricing are aggregated.

## 6. Two design choices: transparent vs. safe Composite

There are two common ways to design the Component API.

### Transparent Composite

Put child-management operations such as `add()` and `remove()` on the common Component interface.

**Benefit:** The client can call all operations through one interface.

**Cost:** A Leaf cannot meaningfully add children. It may have to reject those calls, for example by throwing `UnsupportedOperationException`. That means the interface exposes operations that do not make sense for every component.

### Safe Composite

Keep `add()` and `remove()` only on the Composite class, as in our file-system example.

**Benefit:** The type system prevents callers from adding children to a Leaf.

**Cost:** Code that needs to build or modify a tree must know which objects are composites, or use a separate tree-building API.

There is no universally correct choice. Prefer the API that makes invalid operations hardest to express in your domain.

## 7. Production considerations and pitfalls

1. **Prevent cycles.** A directory must not become its own descendant. Otherwise recursive operations such as `size()` or `print()` can loop forever. A production tree should validate parent/child relationships when attaching nodes.
2. **Choose ownership rules.** Decide whether a child can belong to one parent or several. Shared children turn a tree into a graph and can cause double-counting or repeated traversal.
3. **Consider mutation and concurrency.** If children can change while another thread traverses the composite, define a synchronization or snapshot strategy.
4. **Watch recursive depth.** Extremely deep structures can cause stack overflows. Iterative traversal may be more appropriate for unbounded trees.
5. **Define aggregation semantics.** Summing file sizes is straightforward. Payroll, pricing, permissions, and UI layout may require domain-specific rules.
6. **Avoid unnecessary abstraction.** If your structure is flat and there is no need to treat groups like individual items, a simple collection may be clearer.

## 8. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Treats individual objects and groups uniformly | Can make the design more abstract than necessary |
| Makes recursive tree structures natural | Restricting child operations can complicate the API |
| Adding new Leaf types is often straightforward | Validating tree rules can be challenging |
| Moves traversal/aggregation logic into the object structure | Recursive processing can be expensive for large trees |

## 9. Composite vs. similar patterns

| Pattern | Main intent | Typical example |
|---|---|---|
| **Composite** | Treat an object and a tree of objects uniformly | Files and directories |
| **Decorator** | Add responsibilities to an object by wrapping it | Add compression or encryption to a stream |
| **Adapter** | Convert one interface into another | Wrap a legacy payment SDK |
| **Chain of Responsibility** | Pass a request along a chain of handlers | Request middleware or approval workflow |

### Composite vs. Decorator

Both can use composition and recursive object structures, but their intent differs:

- **Composite** represents part-whole hierarchies. A Composite contains multiple children and delegates an operation to them.
- **Decorator** wraps one component to add or change behavior while preserving its interface.

A directory containing many files is Composite. A stream wrapped with compression is Decorator.

## 10. Advanced interview questions

**Q1. What problem does Composite solve?**

It represents part-whole hierarchies and lets clients treat individual objects and groups through a common Component interface.

**Q2. What are Leaf and Composite?**

A Leaf has no children and performs an operation itself. A Composite stores child Components and often delegates the operation to them recursively.

**Q3. Why does Composite use recursion?**

Because a Composite can contain other Composites. Each level performs the operation on its children until the traversal reaches Leaves.

**Q4. What is the difference between transparent and safe Composite?**

Transparent Composite puts child-management operations on the Component interface, making them available uniformly but potentially invalid on Leaves. Safe Composite exposes those operations only on Composite, improving type safety at the cost of uniformity for tree construction.

**Q5. Does Composite always require a tree?**

The classic pattern is intended for tree-like part-whole structures. If nodes can have multiple parents, the structure becomes a graph and traversal must account for shared nodes and cycles.

**Q6. How is Composite different from Decorator?**

Composite groups children into a hierarchy. Decorator wraps a component to add responsibilities. Their structures can look similar, but their intent and child cardinality differ.

**Q7. What happens when a new Leaf type is added?**

If it implements the Component interface, existing client code and composites can usually work with it without modification.

**Q8. What should you consider before using Composite?**

Confirm that the domain really has part-whole relationships, define child ownership and cycle rules, and decide whether a transparent or safe API is more appropriate.

## 11. Quick revision

- **Composite = part-whole hierarchy.**
- **Component = common interface.**
- **Leaf = individual object with no children.**
- **Composite = container of Components.**
- **Client = uses the common interface and can treat a Leaf and Composite uniformly.**
- **Core mechanism = recursive delegation.**

Remember the distinction: Adapter makes incompatible interfaces work together; Bridge separates two dimensions that should vary independently; Composite represents a hierarchy and lets clients treat a single object and a group consistently.

## 12. Practice task

Extend the file-system example with a `search(String name)` operation:

- A `File` returns itself when its name matches, otherwise returns no result.
- A `Directory` searches each child recursively and combines the results.
- The client should be able to search from the root without knowing how deeply a file is nested.

Then consider how you would prevent adding a directory as its own descendant. This tests both the Composite mechanism and the tree invariants needed in production.
