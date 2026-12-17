# Bridge Design Pattern

> **Category:** Structural design pattern  
> **Core idea:** Separate an abstraction from its implementation so that both can vary independently.

## 1. What problem does Bridge solve?

Imagine you are building a remote-control application. It supports several device types, such as TVs and radios. Later, you want different remote-control features: a basic remote and an advanced remote.

A straightforward inheritance design might create classes such as:

- `BasicTVRemote`
- `AdvancedTVRemote`
- `BasicRadioRemote`
- `AdvancedRadioRemote`

Every time you add a remote type or a device type, you may need more combinations. With *R* remote types and *D* device types, this approach can lead to roughly *R × D* combination classes.

Bridge avoids this combinatorial growth by separating the two dimensions:

- **Abstraction:** the remote-control interface and its higher-level variations.
- **Implementation:** the device operations that a remote uses.

The abstraction holds a reference to the implementation and delegates device-specific work to it.

## 2. Definition

**Bridge is a structural design pattern that separates an abstraction from its implementation so that the two can vary independently.**

It is based on composition: an abstraction *has a reference to* an implementation rather than inheriting all implementation details.

## 3. Main participants

| Participant | Responsibility |
|---|---|
| Abstraction | Defines the high-level interface and holds an Implementor reference. |
| Refined Abstraction | Extends or specializes the high-level abstraction. |
| Implementor | Defines the lower-level operations used by the abstraction. |
| Concrete Implementor | Provides a specific implementation of those operations. |
| Client | Connects an abstraction to an implementation and uses the abstraction. |

The important distinction is that **Abstraction and Implementor are two separate hierarchies**. They communicate through composition and an interface.

## 4. Java example: remotes and devices

We want basic and advanced remotes to work with TVs and radios. We should be able to add a new remote type or device type without creating a class for every combination.

### Step 1: Define the Implementor

```java
interface Device {
    void turnOn();
    void turnOff();
    void setVolume(int volume);
    int getVolume();
}
```

`Device` describes the low-level operations any supported device must provide.

### Step 2: Create Concrete Implementors

```java
class TV implements Device {
    private int volume;

    @Override
    public void turnOn() {
        System.out.println("TV is on");
    }

    @Override
    public void turnOff() {
        System.out.println("TV is off");
    }

    @Override
    public void setVolume(int volume) {
        this.volume = Math.max(0, Math.min(volume, 100));
        System.out.println("TV volume: " + this.volume);
    }

    @Override
    public int getVolume() {
        return volume;
    }
}

class Radio implements Device {
    private int volume;

    @Override
    public void turnOn() {
        System.out.println("Radio is on");
    }

    @Override
    public void turnOff() {
        System.out.println("Radio is off");
    }

    @Override
    public void setVolume(int volume) {
        this.volume = Math.max(0, Math.min(volume, 30));
        System.out.println("Radio volume: " + this.volume);
    }

    @Override
    public int getVolume() {
        return volume;
    }
}
```

`TV` and `Radio` implement the same low-level contract, but each handles it in its own way.

### Step 3: Create the Abstraction

```java
class RemoteControl {
    protected final Device device;

    public RemoteControl(Device device) {
        this.device = device;
    }

    public void powerOn() {
        device.turnOn();
    }

    public void powerOff() {
        device.turnOff();
    }

    public void volumeUp() {
        device.setVolume(device.getVolume() + 1);
    }

    public void volumeDown() {
        device.setVolume(device.getVolume() - 1);
    }
}
```

Notice this field:

```java
protected final Device device;
```

The remote **contains a `Device`**. It does not need to know whether that device is a TV or radio. It delegates the actual operation through the `Device` interface.

### Step 4: Create a Refined Abstraction

```java
class AdvancedRemoteControl extends RemoteControl {

    public AdvancedRemoteControl(Device device) {
        super(device);
    }

    public void mute() {
        device.setVolume(0);
    }
}
```

The advanced remote adds a higher-level feature while reusing the same device implementation contract.

### Step 5: Connect them in the client

```java
public class Main {
    public static void main(String[] args) {
        Device tv = new TV();
        RemoteControl basicRemote = new RemoteControl(tv);
        basicRemote.powerOn();
        basicRemote.volumeUp();

        Device radio = new Radio();
        RemoteControl advancedRemote =
                new AdvancedRemoteControl(radio);
        advancedRemote.powerOn();
        advancedRemote.volumeUp();
        ((AdvancedRemoteControl) advancedRemote).mute();
    }
}
```

Possible output:

```text
TV is on
TV volume: 1
Radio is on
Radio volume: 1
Radio volume: 0
```

The client can also instantiate the advanced remote directly without the cast:

```java
AdvancedRemoteControl remote =
        new AdvancedRemoteControl(new Radio());
remote.powerOn();
remote.mute();
```

### What did Bridge achieve?

We can combine either remote with either device:

| Abstraction hierarchy | Implementation hierarchy |
|---|---|
| `RemoteControl` | `TV` |
| `AdvancedRemoteControl` | `Radio` |

Adding `VoiceRemoteControl` does not require `VoiceTVRemote` and `VoiceRadioRemote` classes. Adding `Projector` requires a new `Device` implementation, not a new subclass for every remote type (provided the device can honor the `Device` contract).

## 5. Understand the structure

```text
                 Abstraction                         Implementor
              RemoteControl -----------------------> Device
                    |                                  ^
                    |                                  |
          Refined Abstraction                 +--------+--------+
        AdvancedRemoteControl                 |                 |
                                             TV               Radio
```

The line from `RemoteControl` to `Device` represents **composition**: the abstraction keeps a reference to an implementor.

## 6. When should you use Bridge?

Use Bridge when:

1. **You have two independent dimensions of variation.** For example, different notification types and different delivery channels.
2. **Inheritance is producing too many combinations.** You are creating classes such as `EmailUrgentNotification`, `SmsUrgentNotification`, `EmailReminderNotification`, and `SmsReminderNotification`.
3. **You need to change implementations independently.** A high-level API should not be tied to a specific database, provider, renderer, or platform implementation.

### Other realistic examples

- **Notifications:** abstraction = alert, reminder, security notification; implementation = email, SMS, push provider.
- **Graphics:** abstraction = shapes; implementation = raster or vector renderer.
- **Storage:** abstraction = file operations; implementation = local disk, S3-compatible storage, or another provider.
- **Reports:** abstraction = report type; implementation = PDF, HTML, or spreadsheet renderer.

These are possible designs, not a reason to introduce Bridge automatically. Use it when the two dimensions genuinely need to evolve independently.

## 7. Bridge in a Spring Boot application

In Spring, the Implementor can be an interface with multiple beans. The abstraction receives one through constructor injection:

```java
public interface MessageSender {
    void send(String destination, String message);
}

@Service
public class Notification {
    private final MessageSender sender;

    public Notification(MessageSender sender) {
        this.sender = sender;
    }

    public void sendAlert(String destination, String message) {
        sender.send(destination, message);
    }
}
```

`EmailSender` and `SmsSender` could be concrete implementations of `MessageSender`. Different notification abstractions can use the same sender contract.

If multiple `MessageSender` beans exist, configure the intended one using `@Qualifier`, `@Primary`, or a deliberate selection strategy. Spring dependency injection helps wire the two sides, but **using an interface and constructor injection alone does not automatically mean the design is Bridge**. The design is Bridge when the abstraction and implementation are intentionally separate variation dimensions.

## 8. Bridge vs similar patterns

| Pattern | Main intent | Key distinction |
|---|---|---|
| Adapter | Make incompatible interfaces work together. | Usually adapts an existing interface to a Target expected by the client. |
| Bridge | Let abstraction and implementation vary independently. | Designed around two separate dimensions of variation. |
| Strategy | Make an algorithm or behavior interchangeable. | Focuses on selecting an algorithm/behavior, rather than separating two class hierarchies. |
| Decorator | Add responsibilities dynamically. | Wraps an object with additional behavior while preserving its interface. |
| Abstract Factory | Create families of related objects. | Focuses on object creation, not independent abstraction and implementation hierarchies. |

### Bridge vs Adapter: common interview question

- **Adapter** is commonly introduced because two existing interfaces do not match. It translates one interface into another.
- **Bridge** is normally designed up front to keep two dimensions independent as the system evolves.

Both can use composition and delegation, so their class diagrams can look similar. Their **intent** is the key difference.

### Bridge vs Strategy

Both commonly use composition and interfaces. Strategy encapsulates interchangeable algorithms. Bridge separates a high-level abstraction from a family of lower-level implementations, allowing both sides to have their own hierarchies.

## 9. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Avoids a large number of combination subclasses. | Adds interfaces and indirection. |
| Lets abstraction and implementation evolve independently. | Can be excessive for a small, stable design. |
| Reduces direct coupling to concrete implementations. | Requires a well-designed implementor contract. |
| Supports runtime composition of different combinations. | A poor abstraction boundary can make the design harder to understand. |

## 10. Common mistakes

- **Confusing Bridge with Adapter:** Focus on intent: independent variation vs interface conversion.
- **Assuming every interface is Bridge:** Two interfaces do not make a Bridge automatically. Look for two independent dimensions and a reference connecting their hierarchies.
- **Putting all device-specific logic in the abstraction:** The abstraction should delegate implementation-specific operations through the Implementor contract.
- **Overengineering:** If there is only one implementation and no realistic need for independent variation, a simpler design may be better.
- **Creating a weak Implementor interface:** Define operations that all intended implementations can meaningfully support. Avoid forcing unrelated implementations into an unsuitable contract.

## 11. Interview questions

**Q1. What problem does Bridge solve?**  
It separates an abstraction from its implementation so both can vary independently, avoiding a growing set of subclasses for every combination.

**Q2. What are the two main hierarchies in Bridge?**  
The Abstraction hierarchy and the Implementor hierarchy.

**Q3. Does Bridge use inheritance or composition?**  
It uses both in different places: inheritance can extend the Abstraction, while composition connects the Abstraction to an Implementor.

**Q4. How is Bridge different from Adapter?**  
Adapter makes an existing incompatible interface usable through a Target interface. Bridge separates two dimensions of variation, usually as part of the design from the beginning.

**Q5. How is Bridge different from Strategy?**  
Strategy encapsulates interchangeable algorithms. Bridge separates two independently evolving hierarchies; its implementation side may contain more than a single interchangeable algorithm.

**Q6. What is the main cost of Bridge?**  
More abstractions, interfaces, and indirection. It is worthwhile only when independent variation justifies that complexity.

**Q7. Can Bridge be used with dependency injection?**  
Yes. Constructor injection can supply a Concrete Implementor to an Abstraction. The application configuration chooses which implementation to wire.

## 12. Quick revision

- **Bridge = separation of two dimensions that should vary independently.**
- Abstraction contains a reference to an Implementor.
- Refined Abstractions extend the high-level API.
- Concrete Implementors provide the low-level behavior.
- Composition connects the two hierarchies.
- Choose Bridge to avoid a combinatorial explosion of subclasses.

**Remember:** Adapter makes incompatible interfaces compatible. Bridge keeps two compatible but independently changing dimensions separate.
