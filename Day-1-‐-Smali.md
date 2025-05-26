# Smali vs Java

#### The First Question which may come to your mind is:

- If the Apps are made in Java then what is this smali, and why is it important ?

#### Well The answer to is quite simple:

- Computers have limitations in understanding numerical values beyond the decimal system (base-10). To represent values greater than 9, they use hexadecimal values (a, b, c, d, etc.) and binary numbers (0s and 1s).
- This implies that computers cannot fully comprehend our number system, and vice versa. We must learn their number systems to bridge this gap.
- While we can learn how computers operate, it is impractical to expect computers to learn our number system.
- Similarly, when we use Java to develop Android applications, the Android system needs to convert the Java code into a format it can understand, known as Smali. This conversion ensures that the Android system can interpret and execute the Java code properly.

Smali is important because it allows developers, reverse engineers and malware analysts to:

- Reverse engineer Android applications
- Modify Android applications
- Create malicious applications
- Identify malicious applications

## What is Smali?

- Smali is a low-level language that is similar to Java bytecode. It is designed to be easy to read and understand, and it can be used to create and modify Android applications. Smali is also used by malware authors to create malicious applications.
- Stands for "assembler" in Icelandic.
- Everything in it are similar to Java (from start import to methods, classes, etc.), only representation of those things are changed nothing else

## What is Baksmali?

- Stands for "disassembler" in Icelandic.
- Also named after the village of Dalvik, as it is the opposite operation of assembling (Smali).

## What is Dalvik Virtual Machine (DVM)?

- The Dalvik Virtual Machine (DVM) is an android virtual machine optimized for mobile devices. It optimizes the virtual machine for memory, battery life and performance.
- Named after the village of Dalvik in Iceland, where the Dalvik Virtual Machine was created. It was written by Dan Bornstein. [Read More](https://en.wikipedia.org/wiki/Dalvik_VM)
- The DVM is responsible to run Android applications. The DVM is responsible for executing the instructions contained in Smali code. When an Android application is installed on a device, the DVM converts the Smali code into a format that the device's processor can understand. This process is known as "dexing".

## Connection to the Dalvik Virtual Machine with Smali

The DVM converts Smali code into a format that the device's processor can understand through the process known as "dexing".

![ ](images/nEEK5.png)

### Let's take an example and try to understand

Since everybody takes example of \`Hello World!\` in this field, let's go with that

- In Java:

![alt text](images/image.png)

- In Smali:

![alt text](images/image-1.png)

#### Now let's Understand this

![Java Main Method](images/154001045-aaf56369-fc0f-4157-a18f-3991e90ddc85.png)

- **Line 1:** In Java, you can simply write `` class HelloWorld {`{your code}`} ``  
  However, in **smali** you must add a capital "**L**" before the class name, like `` .class public **L**HelloWorld {`{your code}`} ``.
  Note that there is **'`.`'** too just before 'class' defining, this is basic syntanx for each method/class/return defining in smali.

The next line in smali: `[Ljava.lang.Object;` is the name for `Object[].class` and `.super` doing function like calling/storing of it

- **Line 2:** `.super Ljava/lang/Object;`

declares that the current class extends the Java class `Object`.

When you create a new class in Java, it automatically **extends** the Java class `Object`. This means that your new class inherits all the methods and variables that are defined in the `Object` class.

A simple way to understand this concept is a family tree. In a family tree, everyone is related to each other. Similarly, in Java, all classes are related to the `Object` class.

For example, let's say you have a class called `Car`. The `Car` class inherits all the methods and variables that are defined in the `Object` class. This means that you can use methods like `toString()`, `equals()`, and `hashCode()` on any `Car` object.

Another way to think about it is that the `Object` class is the **parent class** of all other classes in Java. When you create a new class, you are essentially saying that your new class is a **child** of the `Object` class.

- **Parent Class:** `Vehicle`
- **Child Class:** `Car`

The `Car` class inherits all the properties and methods of the `Vehicle` class. This means that a `Car` object has all the same properties and methods as a `Vehicle` object, such as `make`, `model`, and `year`.

In the same way, all Java classes extend the `Object` class, which means that they inherit all the properties and methods of the `Object` class.

- **Line 4:** `.method public static main([Ljava/lang/String;)V`

declares a public static method named `main` that takes an array of `String` objects as input and returns `void`.

In this case/example the `main` method is like the **front door** of your house. When someone wants to enter your house, they come through the front door. Similarly, when you run a Java program, the JVM enters your program through the `main` method.

Another way is to think of the `main` method as the **starting point** of a race. When a race begins, all the runners start at the same starting line. Similarly, when you run a Java program, the JVM starts executing your program at the `main` method.

- **Line 5:** `.registers 2`

specifies that the method uses two registers. More information on [Day 3 wiki](https://smali.pages.dev/3)

- **Line 7:** `sget-object v0, Ljava/lang/System;->out:Ljava/io/PrintStream;`

retrieves the `PrintStream` object associated with the standard output stream and stores it in register `v0`.

- **Line 9:** `const-string v1, "Hello World!"`

loads the string "Hello World!" into register `v1`.

- **Line 10:** `` invoke-virtual {`{v0, v1}`}, Ljava/io/PrintStream;->println(Ljava/lang/String;)V ``

calls the `println` method on the `PrintStream` object in register `v0`, passing the string in register `v1` as an argument. This prints the string "Hello World!" to the standard output stream.

- **Line 12:** `return-void`

returns from the `main` method.

- **Line 13:** `.end method`

marks the end of the method.

### Class Header

Okay, so we looked at a full example. Now, let's zoom in on the very top of a `smali` file. Think of it like the title and introduction of a book – it tells you some important things about what you're about to read! This top part is called the *Class Header*.

Imagine the *Class Header* is like a little information card for the class. It *always* has a couple of important pieces of information, and *sometimes* it has a few extra details.

Here are the important things you'll find in the *Class Header*:

*   `.class`: (Must-have!) We learned this before. It tells you what the class is called (like a name tag!).
*   `.super`: (Must-have!) We learned this too.  This is like saying "This class is a type of..." It tells you what "parent" class this class comes from (like saying "a dog is a type of animal").
*   `.source`: (Nice to have, but not always there!) This tells you the name of the original `.java` file that this `smali` code came from. It's like saying "This recipe came from Grandma's cookbook."
*   `.implements`: (Sometimes there!) This tells you if the class follows specific "rules" or promises to do certain things. Imagine it's like a scout promising to be helpful and kind.
  - This directive is used to specify that the current class implements one or more interfaces. When a class implements an interface, it must provide concrete implementations for all the methods declared in the interface.
  Example: In Java, you can write:
  ```java
  package com.example;

  class ExampleClass implements MyInterface {
      // Class implementation
  }
  ```
  In Smali, this would be represented as:
  ```smali
  .class public Lcom/example/ExampleClass;
  .super Ljava/lang/Object;
  .source "ExampleClass.java"

  .implements Lcom/example/MyInterface;
  ```
* `.debug`: (Rare to see!)
  - This directive is used to enable or disable debugging information for the class. When debugging information is enabled, the Smali code will include additional information that can be useful for debugging purposes. It's practical implementation is hardly seen in the wild.

### Annotations

Annotations in Smali are similar to annotations in Java. They provide metadata about the class, method, or field, such as its visibility or whether it is deprecated.

They are declared using the `.annotation` directive, followed by the annotation's descriptor and any associated elements. The annotation block is terminated by the `.end annotation` directive.

Here are some examples of annotations in Smali:

```smali
.class public Lcom/example/ExampleClass;
.super Ljava/lang/Object;

.annotation runtime Ljava/lang/Deprecated;
.end annotation

.annotation system Ldalvik/annotation/EnclosingClass;
  value = Lcom/example/OuterClass;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
  accessFlags = 0x0002
  name = "ExampleClass"
  outer = Lcom/example/OuterClass;
.end annotation

# class definition and methods go here
```

In this example:

* `@Deprecated`: This is a **runtime annotation** (indicated by `runtime`) with the descriptor `Ljava/lang/Deprecated;`. It signifies that the `ExampleClass` is deprecated and should no longer be used.
* `@EnclosingClass`: This is a **system annotation** (indicated by `system`) with the descriptor `Ldalvik/annotation/EnclosingClass;`. The `value` element specifies that `ExampleClass` is enclosed within the `Lcom/example/OuterClass;`.
* `@InnerClass`: This is another **system annotation** with the descriptor `Ldalvik/annotation/InnerClass;`. It indicates that `ExampleClass` is an inner class. The annotation includes elements specifying the `accessFlags` (here, `0x0002`, indicating it's a private inner class, you can read more about access flags at https://jakewharton.github.io/dalvik-dx/docs/latest/com/android/dx/rop/code/AccessFlags.html), the `name` of the inner class ("ExampleClass"), and the `outer` class (`Lcom/example/OuterClass;`).

```java
public static final Parcelable.Creator<j> CREATOR = new i(0);
```

The equivalent Smali code with an annotation for the field's generic signature would look like:

```smali
.field public static final CREATOR:Landroid/os/Parcelable$Creator;

  .annotation system Ldalvik/annotation/Signature;
    value = {
      "Landroid/os/Parcelable$Creator<",
      "LC1/j;",
      ">;"
    }
  .end annotation

.end field
```

Here, the `@Signature` annotation (`Ldalvik/annotation/Signature;`) specifies that the `CREATOR` field is a `Parcelable.Creator` parameterized with the type `C1/j`. This preserves the generic type information from the original Java code.

A special annotation, `@Signature` (`Ldalvik/annotation/Signature;`), is used to mark classes or fields that involve generic types. When applied, it defines the generic signature, including any type parameters.

For instance, for a generic interface:

```smali
.class public interface abstract Lcom/example/ExampleClass;
.super Ljava/lang/Object;

.annotation system Ldalvik/annotation/Signature;
  value = {
    "<T:",
    "Ljava/lang/Object;>;",
    "Ljava/lang/Object;"
  }
.end annotation
```

This Smali code defines a generic interface `ExampleClass` with a type parameter `T`, which, when translated to Java, would resemble:

```java
public interface ExampleClass<T> {
  // ...
}
```
