# Java ArrayList Practice

## Overview

This project contains Java practice programs focused on **ArrayList** and its commonly used methods.

The exercises are designed to understand how an `ArrayList` works in Java and how to perform operations such as adding, retrieving, updating, removing, searching, sorting, cloning, and iterating through elements.

## Programs Covered

1. Create an ArrayList, add colors, and print the collection
2. Iterate through all elements in an ArrayList
3. Insert an element at the first position
4. Retrieve an element from a specified index
5. Update a specific ArrayList element
6. Remove the third element
7. Search for an element
8. Sort an ArrayList
9. Copy one ArrayList into another
10. Shuffle elements
11. Reverse elements
12. Extract a portion of an ArrayList
13. Compare two ArrayLists
14. Swap two elements
15. Join two ArrayLists
16. Clone an ArrayList
17. Empty an ArrayList
18. Check whether an ArrayList is empty
19. Trim ArrayList capacity to its current size
20. Increase ArrayList capacity
21. Replace the second element
22. Print all elements using their positions

## Technologies Used

* Java
* Java Collections Framework
* ArrayList
* Collections Class
* VS Code
* Git
* GitHub

## Important Methods Practiced

```java
add()
addAll()
get()
set()
remove()
contains()
size()
clear()
isEmpty()
indexOf()
subList()
clone()
trimToSize()
ensureCapacity()
```

Methods from the `Collections` utility class:

```java
Collections.sort()
Collections.shuffle()
Collections.reverse()
Collections.swap()
```

## Example

```java
import java.util.ArrayList;

public class Example {
    public static void main(String[] args) {

        ArrayList<String> colors = new ArrayList<String>();

        colors.add("Red");
        colors.add("Blue");
        colors.add("Green");

        System.out.println(colors);
    }
}
```

### Output

```text
[Red, Blue, Green]
```

## How to Run

Compile the Java program:

```bash
javac q1.java
```

Run the program:

```bash
java q1
```

## Learning Objectives

Through these exercises, I practiced:

* Creating and initializing an ArrayList
* Adding and removing elements
* Accessing elements using indexes
* Updating existing elements
* Iterating through an ArrayList
* Searching for elements
* Sorting and reversing elements
* Swapping and shuffling elements
* Copying and cloning ArrayLists
* Checking whether an ArrayList is empty
* Understanding ArrayList size and capacity

## Author

**Tharun Sammeta**

Java Collections Framework Practice
