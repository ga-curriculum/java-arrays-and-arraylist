# ![[tktk Module Name] - tktk Microlesson Name](./assets/collections.png)

**Learning objective:** By the end of this lesson, students will be able to demonstrate how to initialize, modify, and use the dynamic resizing capabilities of ArrayLists for data management. 

## Demo: Problems With Arrays (10 min)

What if we decide we want an array to include four things instead of three? For example, let's go back to our `favoriteThings` array and add `"chocolate"` as the fourth favorite thing:

```java
  public static void addFourthFav() {
    String[] favoriteThings = {"roses","whiskers on kittens","raindrops"};
    favoriteThings[3] = "chocolate"; // check: why 3 and not 4?
    System.out.println(Arrays.toString(favoriteThings));
  }
```

That throws an `ArrayIndexOutOfBoundsException`.

Why? As mentioned, arrays are fixed in size. To add `"chocolate"` as a fourth item in the array, we would have to create a new array of a larger size, copy the info over, and then initialize the additional elements:

```java
  public static void addFourthFav() {
    String[] favoriteThings = {"roses","whiskers on kittens","raindrops"};
    String[] favoriteThingsLarge = new String[4];

    System.arraycopy(favoriteThings, 0, favoriteThingsLarge, 0, 3);
    favoriteThingsLarge[3] = "chocolate";

    System.out.println(Arrays.toString(favoriteThingsLarge));
  }
```

Fortunately, Java has provided something better: **collections**.

----

## Demo: Collections (15 min)

Collections not only provide us with more convenience methods — allowing us to do more things with the data we have — they also **increase in size automatically** if needed.

Just like data types, we can use many different collection classes, each of which provides some distinct functionality. But for today, we'll focus on just one of them: `ArrayList`.

#### `ArrayList`

Let's take the array we made of favorite things and convert it into an `ArrayList`:

```java
  import java.util.ArrayList;

  public static void main(String[] args) {
      // initialize ArrayList
      ArrayList<String> favoriteThings = new ArrayList<>();
      
      // add items
      favoriteThings.add("bright copper kettles");
      favoriteThings.add("brown paper packages tied up with strings");
  }
```

Note that the data type of each element is defined in angle brackets, `<>`. This data type could be any object type. So, if you created a `Person` object, you could create an `ArrayList` of `Person` (i.e., an `ArrayList<Person>`).

If you want to make an `ArrayList` of a primitive type, you need to use a "boxed" version of that type in the angle brackets. For example, if you want to store data of type `int`, you would use an `ArrayList<Integer>`.

#### Manipulating an `ArrayList`

An `ArrayList` is an object with methods, which makes it much easier to manipulate than a simple array.

Check out the following methods:

```java
    // To print, no need to explicitly convert it to a String first
    // because ArrayList has a toString() method, which automatically gets called here:
    System.out.println("favoriteThings = " + favoriteThings);

    // add(item) adds to the end of the list:
    favoriteThings.add("chocolate");
    System.out.println("favoriteThings = " + favoriteThings);

    // add(index, item) adds to the list at the specified index and moves all other entries over.
    // Check: What you would have to do with a simple array in order to do that?
    favoriteThings.add(1, "warm woolen mittens");
    System.out.println("favoriteThings = " + favoriteThings);

    // set(index, item) replaces the item at the given index with a new one:
    favoriteThings.set(0, "tarnished copper kettles");
    System.out.println("favoriteThings = " + favoriteThings);

    // To search for an entry:
    int indexOfIceCream = favoriteThings.indexOf("icecream");
    if(indexOfIceCream != -1) {
      String ic = favoriteThings.get(indexOfIceCream);
      System.out.println("ic = " + ic);
    } else {
      System.out.println("icecream not found");
    }

    // Here's another good one: To get number of things in the ArrayList:
    favoriteThings.size();
    System.out.println("favoriteThings.size() = " + favoriteThings.size());
```

> **Knowledge Check**: What are the advantages of using an `ArrayList` over an array?

_Written by Kristen Tonga_