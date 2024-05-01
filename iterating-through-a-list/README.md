# ![[tktk Module Name] - tktk Microlesson Name](./assets/iterating-through-a-list.png)

**Learning objective:** By the end of this lesson, students will be able to manipulate elements within arrays and array lists focusing on list navigation and data handling. 

## Guided Practice: Iterating Through a List With `for` Loops (15 min)

#### The `for` Loop

Remember the `for` loop? We used it in the control flow lesson to print something to the command line a set number of times.

> **Knowledge Check**: What's the syntax of a basic `for` loop?

The `for` loop is also commonly used with arrays and collections to iterate through each of the elements and do something with each entry.

For example, let's create a list of five movies and iterate through it, printing each one to the command line.

<!-- **Instructor Note**: Get movie suggestions from the class. -->

```java
  public static void main(String[] args) {
    ArrayList<String> movieList = new ArrayList<>();
    movieList.add(/*student suggestion here*/); // x5
    printMovies(movieList);
  }

  public static void printMovies(ArrayList<String> movies) {
    for (int i = 0; i < movies.size(); i++) {
      System.out.println("where i = " + i + ": " + movies.get(i));
    }
  }

```

To recap, a `for` loop has an initialization stage (where `i` is initialized), a termination condition (which includes the logic for when the loop stops), and an increment stage (which will occur upon the completion of each loop).

#### The Enhanced `for` Loop

There's also another `for` loop syntax made especially for arrays and lists. This is sometimes referred to as the **enhanced** `for` loop:

```java
 for (String movie : movieList) {
  System.out.println("I love " + movie + "!");
 }
```

The enhanced `for` loop is the form recommended by Oracle for arrays and collections.

A normal `for` loop is still useful sometimes: It makes it easier to work with the index of each item alongside its value or modify the collection while you're iterating over it. But, if you just need to do something with each element, the enhanced `for` loop is cleaner and more efficient.

> **Knowledge Check**: Why might you want to iterate through an array?

_Written by Kristen Tonga_