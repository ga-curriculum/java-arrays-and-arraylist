<h1>
  <span class="headline">Java Arrays and ArrayList</span>
  <span class="subhead">Iterating Through a List</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to code for loops using arrays and ArrayLists by understanding it's pecularities.

## An introduction to array-based iterations
Since arrays are a collection of elements of the same data type, they are handy in iterating `for` loops based on the number of elements in them.

##  `for` loop using an array

A normal `for` loop is the traditional way to iterate through arrays. However, you'll uss the `index` to access each element individually and `length` to specify the number of iterations.

Example:

```java
public class NormalForLoopExample {
    public static void main(String[] args) {
        // Declare and initialize an array
        int[] numbers = {10, 20, 30, 40, 50};

        // Iterate through the array using a normal for loop
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("Element at index " + i + ": " + numbers[i]);
        }
    }
}
```

## The enhanced `for` loop
The enhanced `for` loop (colloquially called a for-each loop) is a simplified way to iterate through arrays. It automatically traverses all elements without requiring an `index`, and is less verbose.

Syntax:
```java
for (dataType element : array) {
    // Code block accessing the element
}
```

Example:
```java
public class EnhancedForLoopExample {
    public static void main(String[] args) {
        // Declare and initialize an array
        int[] numbers = {10, 20, 30, 40, 50};

        // Iterate through the array using an enhanced for loop
        for (int num : numbers) {
            System.out.println("Number: " + num);
        }
    }
}
```

## The enhanced `for` loop for ArrayLists

The enhanced for loop also works with ArrayLists. It iterates through all the elements in the ArrayLists.

Syntax:
```java
for (dataType element : arrayList) {
    // Access element
}
```

Example:
```java
import java.util.ArrayList;

public class ArrayListEnhancedForLoopExample {
    public static void main(String[] args) {
        // Declare and initialize an ArrayList
        ArrayList<String> fruits = new ArrayList<>();
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Cherry");
        fruits.add("Date");
        fruits.add("Elderberry");

        // Iterate through the ArrayList using an enhanced for loop
        for (String fruit : fruits) {
            System.out.println("Fruit: " + fruit);
        }
    }
}
```

