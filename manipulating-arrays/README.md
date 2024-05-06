# ![[tktk Module Name] - tktk Microlesson Name](./assets/manipulating-arrays.png)

**Learning objective:** By the end of this lesson, students will be able to apply basic array manipulations using both indexing and the arrays class method. 

## Demo: Manipulating Arrays (15 min)

Arrays can also be created and initialized with one statement. The length of the array is automatically determined by the number of elements inside the curly braces.

```java
  class FavoriteThings {
    public static void main(String[] args) {
      // Shortened syntax: Assign variable, allocate memory, and initialize values all in one statement.
      String[] favoriteThings = {
        "raindrops",
        "roses",
        "whiskers on kittens"
      } // Length will be inferred as 3.
    }
  }
```

#### Manipulating Basic Arrays

Let's take a look at some basic things you can do with an array.

Note that indexing (getting or setting the item based on its position in the array) and determining the length of the array have built-in syntax, while some less fundamental operations are performed by using methods on the `Arrays` object. This is similar to adding two numbers together by writing `a + b`, but using methods on the `Math` object to do more esoteric things like rounding.

```java
import java.util.Arrays;

class ArrayManipulationDemo {
    public static void main(String[] args) {
        // Initialize array:
        int[] primeNumbers = { 5, 3, 11, 7, 2 }; // next 13, 17, 19, 23

        // Get the element at a specified index:
        int firstPrime = primeNumbers[0];
        System.out.println("index 0: " + firstPrime);

        // Print it:
        System.out.println(Arrays.toString(primeNumbers));

        // Sort it:
        Arrays.sort(primeNumbers);
        System.out.println(Arrays.toString(primeNumbers));

        // Get its length:
        System.out.println(primeNumbers.length); // it's a property, not a method (we'll talk about this later)

        // See if value is found in array, returns -1 if not found.
        // Note: binarySearch() only works if the array is sorted:
        int indexOf11 = Arrays.binarySearch(primeNumbers, 11);
        System.out.println("index of 11: " + indexOf11);

        // Check: how to get the value?
        if(indexOf11 >= 0) {
            System.out.println("looking for 11, found value: " + primeNumbers[indexOf11]);
        }
    }
}
```

#### Error Checking

Now, what if we searched for a value that isn't in the array? Let's see if `10` is a prime number.

<!-- **Instructor Note**: Add the lines below, leaving out the commented code. Throw the exception, ask the students why it was thrown, and ONLY THEN should you add in the >=0 check commented out above and below.-->

```java
int[] primeNumbers = {5,3,11,7,2};

int indexOf10 = Arrays.binarySearch(primeNumbers, 10);
System.out.println("index of 10: " + indexOf10);
if (indexOf10 >= 0) {
  System.out.println("looking for 10, found value: " + primeNumbers[indexOf10]);
}
```

An exception is thrown when the computer is asked to do something it can't do, like accessing index `-1` or `4` in a four-element array. Exceptions bubble up and, unless caught (which we'll talk about in a later lesson), cause the program to quit.

It's important to consider when the results of our actions might throw an exception and add checks as needed.

> **Knowledge Check**: If an array is five elements long, what happens if we look for `myArray[5]`?

_Written by Kristen Tonga_