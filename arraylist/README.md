<h1>
  <span class="headline">Java Arrays and <code>ArrayList</code></span>
  <span class="subhead"><code>ArrayList</code></span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to explain the difference between Java arrays and `ArrayList` and work with an `ArrayList`.

## Introduction to `ArrayList`

An `ArrayList` in Java is an object similar to an array but with the added benefit that it can grow or shrink dynamically as elements are added or removed.

Unlike arrays, whose size is fixed once declared, the `ArrayList` is more flexible and allows you to work with a variable number of elements more easily.

An `ArrayList` offers many built-in methods for adding, removing, and manipulating elements.

## Declaring and initializing an `ArrayList`

```java
import java.util.ArrayList;

public class ArrayListExample {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        
        // Adding elements
        names.add("Alice");
        names.add("Bob");
        names.add("Charlie");

        // Displaying the ArrayList
        System.out.println("Names: " + names);
    }
}
```

1. ArrayList class is a part of `java.util package`. Hence, the first step in using `ArrayList` is to `import` this package.
2. The syntax for declaring an ArrayList is `ArrayList<Type> listName = new ArrayList<>();`
3. An `ArrayList`'s elements must be Java objects, and not primitive data types. To build an ArrayList of primitive data types, you must use their corresponding wrapper classes as `Type` in the declaration statement.

   In Java, wrapper classes are used to represent the primitive data types as objects. Each primitive data type has a corresponding wrapper class. These **wrapper classes** allow primitives to be treated like objects.
4. **Wrapper classes for primitive data types:**

   | Primitive type | Wrapper Class |
   |:--------------:|:-------------:|
   |   `boolean`    |   `Boolean`   |
   |     `byte`     |    `Byte`     |
   |     `char`     |  `Character`  |
   |    `short`     |    `Short`    |
   |     `int`      |   `Integer`   |
   |     `long`     |    `Long`     |
   |    `float`     |    `Float`    |
   |    `double`    |   `Double`    |

5. Values are initialized/added using an instance method of the ArrayList class called `add`.

## Common operations on an `ArrayList`

The following table lists some common operations that can be performed on an `ArrayList`, along with the method used to perform the operation, and an example of how to use it.

| Operation                                  | Method                | Example                                     |
|:-------------------------------------------|:----------------------|:--------------------------------------------|
| Add an element.                            | `add(element)`        | `names.add("Alice")`                        |
| Add at a specific index.                   | `add(index, element)` | `names.add(1,"Bob")`                        |
| Get an element.                            | `get(index)`          | `String name = names.get(0)`                |
| Update an element.                         | `set(index, element)` | `names.set(0,"Alice")`                      |
| Remove an element by index.                | `remove(index)`       | `names.remove(0)`                           |
| Remove an element by value.                | `remove(object)`      | `names.remove("Alice")`                     |
| Check size.                                | `size()`              | `System.out.println(names.size())`          |
| Check if the `ArrayList` contains a value. | `contains(object)`    | `System.out.println(names.contains("Bob"))` |
| Clear all elements.                        | `clear()`             | `names.clear()`                             |
| Check if the ArrayList is empty.           | `isEmpty()`           | `System.out.println(names.isEmpty())`       |

## Comparison of Arrays and `ArrayList`

The information in this table will help you decide when to use arrays and when to use an `ArrayList`.

| Feature         | Array                                       | `ArrayList`                                                    |
|:----------------|:--------------------------------------------|:---------------------------------------------------------------|
| **Size**        | Fixed in size once created.                 | Dynamic. It can grow and shrink.                               |
| **Type**        | Can store primitive data types and objects. | Can store only objects. Use wrappers for primitive data types. |
| **Flexibility** | Limited ways to easily manipulate.          | More easily manipulated.                                       |
| **Performance** | More memory efficient.                      | Slightly less memory efficient.                                |
