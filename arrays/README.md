<h1>
  <span class="headline">Java Arrays and <code>ArrayList</code></span>
  <span class="subhead">Arrays</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to create and manipulate Java arrays.

## Introduction to arrays

An array is a Java object containing a collection of variables, called **elements**, of the same data type stored in a contiguous block of memory.

**Key features of arrays:**

- The number of elements in an array is called its **size**. Arrays are fixed in size. Once declared, its size cannot change.
- Each element has a corresponding **index** number, starting from `0`.
- All elements can hold data of the same primitive data type or Java objects (like `String`, `Array`, etc.)

## Declaring an array

To use an array in Java, you must first declare it.

Syntax: `dataType[] arrayName;`

Examples:

```java
String[] args
int[] numbers;
double[] prices;
```

## Initializing an array

There are two ways to initialize arrays.

1. **With size only:** You can create an array with a specific size. All elements are initialized to default values ( `0` for `int`, `null` for `objects`, etc.).

    Syntax: `dataType[] arrayName = new dataType[size];`

    Example:

    ```java
    // Creates an array of size 5, all initialized to 0
    int[] numbers = new int[5];
    ```

    | INDEX   | 0 | 1 | 2 | 3 | 4 |
    | ------- |---|---|---|---|---|
    | ELEMENT | 0 | 0 | 0 | 0 | 0 |

2. **With size and values:** You can initialize an array directly with values using curly braces `{}`

    Syntax: `dataType[] arrayName = {value1, value2, ..., valueN};`

    Example:

    ```java
    // Creates an array of size 5, each initialized to the value specified in sequence
    int[] numbers = {10, 20, 30, 40, 50};
    ```

    | INDEX   |  0 |  1 |  2 |  3 |  4 |
    | ------- |----|----|----|----|----|
    | ELEMENT | 10 | 20 | 30 | 40 | 50 |

## `Length` property of an array

`length` is a property of any array object. It can be used to get the size of the array, as shown below.

Example:

```java
int[] numbers = {1, 2, 3, 4};
System.out.println(numbers.length); // Outputs: 4
```

## Accessing array elements

You access elements using their `index`.

Syntax: `arrayName[index]`

Example:

```java
int[] numbers = {10, 20, 30, 40, 50};
System.out.println(numbers[0]); // Outputs: 10
System.out.println(numbers[3]); // Outputs: 40
```

## Updating array elements

You can assign new values to specific indices.

Example:

```java
int[] numbers = {10, 20, 30, 40, 50};
System.out.println(numbers[2]); // Outputs: 30
numbers[2] = 100; // Changes the 3rd element
System.out.println(numbers[2]); // Outputs: 100
```

## Manipulating array elements

The `java.util.Arrays` class is a utility class that provides static methods for manipulating arrays in Java. These methods simplify common operations, such as sorting, searching, and converting arrays to strings.

Example:

```java
import java.util.Arrays;

class ArrayManipulationDemo {
    public static void main(String[] args) {
        // Initialize array:
        int[] primeNumbers = { 5, 3, 11, 7, 2 }; // next 13, 17, 19, 23

        // Print the array as a string
        System.out.println(Arrays.toString(primeNumbers));

        // Sort the array and print it as a string
        Arrays.sort(primeNumbers);
        System.out.println(Arrays.toString(primeNumbers));

        // See if value is found in array, returns -1 if not found.
        // Note: binarySearch() only works if the array is sorted:
        int indexOf11 = Arrays.binarySearch(primeNumbers, 11);
        System.out.println("index of 11: " + indexOf11);

        // Check: did we get a value?
        if(indexOf11 >= 0) {
            System.out.println("looking for 11, found value: " + primeNumbers[indexOf11]);
        }
    }
}
```

## Exercising caution while using arrays

1. Accessing an index outside the array range causes a runtime error.

    ```java
    int[] numbers = {10, 20};
    System.out.println(numbers[2]); // Throws ArrayIndexOutOfBoundsException
    ```

2. Arrays cannot dynamically grow or shrink. You need to take this into account while initializing the array.
3. Be cautious of default values (`0`, `false`, `null`) in uninitialized elements.
