<h1>
  <span class="headline">Java Arrays and ArrayList</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Solutions for arrays and ArrayLists independent practice exercises

### Challenge 1: Working with `double` arrays

1. Create an array of doubles called `temperatures`.
2. Add five temperature values measured at five different times of the day.
3. Use the enhanced `for` loop to calculate the sum of all the temperature values and print it.
4. Use the array's `length` property to calculate a day's average temperature and print it.

#### Solution

```java
public class TemperatureCalculator {

    public static void main(String[] args) {
        // Step 1: Create an array of doubles called 'temperatures'
        // Array to store temperatures measured at different times
        double[] temperatures = new double[5]; 

        // Step 2: Add five temperature values measured at five different times of the day
        temperatures[0] = 72.5; // Morning
        temperatures[1] = 75.0; // Late morning
        temperatures[2] = 78.3; // Noon
        temperatures[3] = 74.2; // Evening
        temperatures[4] = 70.8; // Night

        // Step 3: Calculate the sum of all temperature values using an enhanced for loop
        double sum = 0; // Variable to store the sum of temperatures
        for (double temp : temperatures) {
            sum += temp; // Add each temperature to the sum
        }
        System.out.println("Sum of temperatures: " + sum);

        // Step 4: Calculate the average temperature using the length property of the array
        // Divide the sum by the number of elements
        double average = sum / temperatures.length;
        System.out.println("Average temperature: " + average);
    }
}
```

### Challenge 2: Working with `String` ArrayLists

1. Create an ArrayList of your top ten favorite books.
2. Add ten book titles to it.
3. Check if a specific title is in the list.
4. Print the total number of books.

#### Solution

```java
import java.util.ArrayList;

public class FavoriteBooks {

    public static void main(String[] args) {
        // Step 1: Create an ArrayList to store favorite book titles
        // ArrayList to hold book titles
        ArrayList<String> favoriteBooks = new ArrayList<>(); 

        // Step 2: Add ten book titles to the ArrayList
        favoriteBooks.add("To Kill a Mockingbird");
        favoriteBooks.add("1984");
        favoriteBooks.add("Pride and Prejudice");
        favoriteBooks.add("The Great Gatsby");
        favoriteBooks.add("The Catcher in the Rye");
        favoriteBooks.add("Moby-Dick");
        favoriteBooks.add("The Lord of the Rings");
        favoriteBooks.add("The Hobbit");
        favoriteBooks.add("Harry Potter and the Sorcerer's Stone");
        favoriteBooks.add("Jane Eyre");

        // Step 3: Check if a specific title is in the list
        String bookToCheck = "1984"; // Title to search for
        if (favoriteBooks.contains(bookToCheck)) {
            System.out.println("'" + bookToCheck + "' is in the list of favorite books.");
        } else {
            System.out.println("'" + bookToCheck + "' is NOT in the list of favorite books.");
        }

        // Step 4: Print the total number of books in the ArrayList
        int totalBooks = favoriteBooks.size(); // Get the size of the ArrayList
        System.out.println("Total number of favorite books: " + totalBooks);
    }
}
```
