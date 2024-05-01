# ![[tktk Module Name] - tktk Microlesson Name](./assets/creating-arrays.png)

**Learning objective:** By the end of this lesson, students will be able to create and manipulate arrays by declaring, initializing, and access elements. 

## Opening (5 min)

So far, we've stored all of the information for our programs in individual variables. That works for a small amount of information, but what if we had to manage larger sets of data? For instance, what if we had credit card transactions in a customer's banking app? Would we want to store every transaction in its own variable or have a single variable hold all transactions at once?

>  In pairs, take 1–2 minutes to come up with a few more examples of when storing our data in a collection would be beneficial (data situations or sample programs).

----

## Introduction: Basic Arrays (5 min)

An array is a container object that holds a **fixed** number of values of **a single type**. You've already seen an example in the `main` method.

<!-- **Instructor Note**: Draw a picture on the board similar to the one below to visually display each element and corresponding index.-->

<details>

<summary> Knowledge Check: This is different than arrays in JavaScript. How so?</summary>

   In JS, arrays aren't fixed in size.

</details>

Each item in an array is called an **element**, and each element can be accessed by its **index**. The index of elements starts at `0`. Visually, this means:

  INDEX  | 0 | 1 | 2 | 3 | 4
  -------|---|---|---|---|---
| ELEMENT| x | x | x | x | x |

> **Knowledge Check**: If a fixed size is required, how would we add more space?

----

## Demo: Creating Arrays (5 min)

Let's create an array together:

<!-- **Instructor Note**: Explain each piece of syntax here.-->

```java
  class ArrayDemo {
    public static void main(String[] args) {
      // Declares an array of integers.
      int[] anArray; // Note data type, followed by [] indicating array.

      // Allocates memory for 10 integers:
      anArray = new int[10];

      // Assign elements:
      anArray[0] = 111;
      anArray[1] = 222; // And so on...

      // Access elements:
      System.out.println("Element at index 0: " + anArray[0]);
      System.out.println("Element at index 1: " + anArray[1]); // and so on
      System.out.println("The array has a size of " + anArray.length);
    }
  }
```

> **Knowledge Check**: How would you find the index of the last element in the array using the `length` property?

----

## Independent Practice: Creating Arrays (10 min)

Create a `String` array containing **three** of your favorite things. Print the result to the command line.

<!--**Instructor Note**: Review how you would create `String[] favoriteThings;`-->

<details>
  
<summary>Check: What are the three steps of creating an array?</summary>

  1. Declare variable.
  2. Allocate memory.
  3. Initialize or assign values.

</details> 

_Written by Kristen Tonga_