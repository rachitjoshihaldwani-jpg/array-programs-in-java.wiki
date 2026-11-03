
# Introduction to Array Programs in Java

In Java, an array is a data structure that stores multiple values of the same data type in a single variable. Each element in an array is accessed using an index, starting from 0.

[Array Programs in Java](https://www.tpointtech.com/array-programs-in-java) help developers perform operations such as searching, sorting, reversing, copying, and calculating the sum of elements. Practicing these programs improves problem-solving skills and builds a strong foundation for data structures and algorithms.

In this tutorial, we will explore common Java array programs with source code, output, and explanations.

What Is an Array in Java?

An array in Java is an object that stores a fixed number of elements of the same type. The size of an array is specified when it is created and cannot be changed afterward.

Syntax

dataType[] arrayName = new dataType[size];

Here:

dataType specifies the type of elements.

arrayName is the name of the array.

size specifies the number of elements.

Example

public class Main {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = 0; i < numbers.length; i++) {
            System.out.println(numbers[i]);
        }
    }
}

Output

10
20
30
40
50

Explanation: The program creates an integer array and uses a for loop to access and print each element.

Common Array Programs in Java

The following examples demonstrate frequently used array operations in Java.

1. Java Program to Print Array Elements

This program prints all elements of an array using a for loop.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};

        System.out.println("Array elements:");

        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}

Output

Array elements:
10 20 30 40 50

Explanation

The loop starts at index 0 and continues until it reaches the last valid index. The arr.length property returns the number of elements in the array.

2. Java Program to Find the Sum of Array Elements

The sum of an array is calculated by adding all its elements.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }

        System.out.println("Sum = " + sum);
    }
}

Output

Sum = 150

Explanation

The variable sum starts at zero. The loop adds each array element to it until every element has been processed.

3. Java Program to Find the Average of Array Elements

The average is calculated by dividing the sum of all elements by the number of elements.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int sum = 0;

        for (int value : arr) {
            sum += value;
        }

        double average = (double) sum / arr.length;

        System.out.println("Average = " + average);
    }
}

Output

Average = 30.0

Explanation

The enhanced for loop visits each element and adds it to sum. Casting the sum to double allows the program to calculate an average that includes a fractional part when necessary.

4. Java Program to Find the Largest Element in an Array

This program finds the maximum value in an integer array.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {25, 10, 45, 5, 30};

        int largest = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > largest) {
                largest = arr[i];
            }
        }

        System.out.println("Largest element = " + largest);
    }
}

Output

Largest element = 45

Explanation

The program initially assumes that the first element is the largest. It compares every remaining element with the current maximum and updates the value whenever a larger element is found.

5. Java Program to Find the Smallest Element in an Array

The smallest element is the minimum value present in the array.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {25, 10, 45, 5, 30};

        int smallest = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < smallest) {
                smallest = arr[i];
            }
        }

        System.out.println("Smallest element = " + smallest);
    }
}

Output

Smallest element = 5

Explanation

The program starts with the first element as the smallest value. It then checks every other element and updates smallest whenever it finds a lower value.

6. Java Program to Reverse an Array

Reversing an array means changing the order of its elements so that the last element becomes the first.

Code

import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5};

        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
            right--;
        }

        System.out.println(Arrays.toString(arr));
    }
}

Output

[5, 4, 3, 2, 1]

Explanation

The program swaps the first and last elements, then moves toward the center. It continues until the two pointers meet or cross.

This approach reverses the array in place without creating another array.

7. Java Program to Sort an Array in Ascending Order

Sorting arranges array elements in a specific order. Ascending order means arranging values from smallest to largest.

Code

import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {40, 10, 50, 20, 30};

        Arrays.sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}

Output

[10, 20, 30, 40, 50]

Explanation

The Arrays.sort() method sorts the integer array in ascending order. It is a convenient option when a built-in sorting method is suitable for the task.

8. Java Program to Sort an Array in Descending Order

Descending order arranges values from largest to smallest.

For a primitive int[], one straightforward approach is to sort the array in ascending order and then reverse it.

Code

import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {40, 10, 50, 20, 30};

        Arrays.sort(arr);

        for (int i = 0; i < arr.length / 2; i++) {
            int temp = arr[i];
            arr[i] = arr[arr.length - 1 - i];
            arr[arr.length - 1 - i] = temp;
        }

        System.out.println(Arrays.toString(arr));
    }
}

Output

[50, 40, 30, 20, 10]

Explanation

First, Arrays.sort() sorts the array in ascending order. The second loop reverses the sorted array, producing descending order.

9. Java Program to Search an Element in an Array

Searching is the process of checking whether a particular value exists in an array.

The following program uses linear search, which checks elements one by one.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int key = 30;
        int index = -1;

        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == key) {
                index = i;
                break;
            }
        }

        if (index != -1) {
            System.out.println(
                    "Element found at index " + index);
        } else {
            System.out.println("Element not found");
        }
    }
}

Output

Element found at index 2

Explanation

The program compares each element with the search value, 30. When it finds a match, it stores the index and stops searching.

If no matching element exists, the index remains -1.

10. Java Program to Find the Second Largest Distinct Element

This program finds the second-largest distinct value in an array without sorting it.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 40, 20, 50, 30};

        Integer largest = null;
        Integer secondLargest = null;

        for (int value : arr) {
            if (largest == null || value > largest) {
                if (largest == null || value != largest) {
                    secondLargest = largest;
                    largest = value;
                }
            } else if (value != largest &&
                       (secondLargest == null ||
                        value > secondLargest)) {
                secondLargest = value;
            }
        }

        if (secondLargest != null) {
            System.out.println(
                    "Second largest = " + secondLargest);
        } else {
            System.out.println(
                    "No second-largest distinct element");
        }
    }
}

Output

Second largest = 40

Explanation

The program tracks the largest and second-largest distinct values while iterating through the array.

If the array contains fewer than two distinct values, no second-largest distinct element exists.

11. Java Program to Copy One Array into Another

Copying an array means creating another array containing the same element values.

Code

import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] original = {10, 20, 30, 40, 50};

        int[] copy = Arrays.copyOf(
                original, original.length);

        System.out.println(
                "Original array: "
                + Arrays.toString(original));

        System.out.println(
                "Copied array: "
                + Arrays.toString(copy));
    }
}

Output

Original array: [10, 20, 30, 40, 50]
Copied array: [10, 20, 30, 40, 50]

Explanation

The Arrays.copyOf() method creates a new array containing the values from the original array. For a primitive array such as int[], changes to one array's elements do not change the corresponding elements in the other.

12. Java Program to Find Duplicate Elements in an Array

Duplicate elements are values that appear more than once in an array.

Code

import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 20, 40, 10, 50};

        Set<Integer> seen = new HashSet<>();
        Set<Integer> duplicates = new HashSet<>();

        for (int value : arr) {
            if (!seen.add(value)) {
                duplicates.add(value);
            }
        }

        System.out.println(
                "Duplicate elements: " + duplicates);
    }
}

Possible Output

Duplicate elements: [20, 10]

The order of elements in the output is not guaranteed because HashSet does not maintain insertion order.

Explanation

The seen set stores values encountered for the first time. If a value is already present, the program adds it to the duplicates set.

Each duplicate value appears only once in the resulting set.

13. Java Program to Remove Duplicate Elements from an Array

This program removes repeated values while preserving the order of their first occurrences.

Code

import java.util.LinkedHashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 20, 40, 10, 50};

        Set<Integer> unique = new LinkedHashSet<>();

        for (int value : arr) {
            unique.add(value);
        }

        System.out.println(
                "Array without duplicates: " + unique);
    }
}

Output

Array without duplicates: [10, 20, 30, 40, 50]

Explanation

A LinkedHashSet stores unique values and preserves their insertion order. The program adds every array element to the set, automatically excluding repeated values.

The result is a set rather than an array. If an actual array is required, the set can be converted into one.

14. Java Program to Count Even and Odd Numbers in an Array

This program counts how many elements are even and how many are odd.

Code

public class Main {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5, 6};

        int even = 0;
        int odd = 0;

        for (int value : arr) {
            if (value % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        System.out.println("Even numbers: " + even);
        System.out.println("Odd numbers: " + odd);
    }
}

Output

Even numbers: 3
Odd numbers: 3

Explanation

The modulo operator (%) returns the remainder after division. If value % 2 == 0, the number is even; otherwise, it is odd.

15. Java Program to Merge Two Arrays

Merging two arrays means combining their elements into a single array.

Code

import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] first = {10, 20, 30};
        int[] second = {40, 50, 60};

        int[] merged = new int[
                first.length + second.length];

        System.arraycopy(
                first, 0, merged, 0, first.length);

        System.arraycopy(
                second, 0, merged, first.length,
                second.length);

        System.out.println(
                "Merged array: " + Arrays.toString(merged));
    }
}

Output

Merged array: [10, 20, 30, 40, 50, 60]

Explanation

The program creates a new array large enough to hold both input arrays. The first System.arraycopy() copies the first array, while the second copies the remaining elements immediately after it.

Important Array Concepts in Java

Understanding the following concepts makes it easier to write array programs correctly.

1. Array Index

An array index identifies an element's position. Java array indexing begins at 0.

For example, in int[] arr = {10, 20, 30}, the value 10 is at index 0, 20 is at index 1, and 30 is at index 2.

2. Array Length

The length property returns the number of elements in an array.

int[] arr = {10, 20, 30};

System.out.println(arr.length);

Output:

3

Remember that length is a property of arrays, not a method. Write arr.length, not arr.length().

3. ArrayIndexOutOfBoundsException

Java throws an ArrayIndexOutOfBoundsException when code attempts to access an array using an invalid index.

For an array of length 5, valid indexes range from 0 to 4.

4. One-Dimensional and Multidimensional Arrays

A one-dimensional array stores elements in a single sequence. A multidimensional array, such as a two-dimensional array, organizes values into rows and columns.

Example:

int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};

This example creates a two-dimensional integer array with two rows and three columns.

Advantages of Array Programs in Java

Array programs offer several benefits:

Efficient data organization: Multiple values of the same type can be stored in one array.

Fast element access: An elemen can be accessed directly using its index.

Code reuse: Array-processing methods can be used for different datasets.

Algorithm practice: Arrays help learners understand searching, sorting, and data manipulation.

Foundation for data structures: Array knowledge is useful when studying stacks, queues, heaps, and other data structures.

Interview preparation: Array problems are common in programming exercises and technical interviews.

Applications of Arrays in Java

Arrays are widely used in software development.

Student management systems: Store marks, grades, and student-related numerical data.

Data analysis: Process numerical measurements and statistical values.

Sorting and searching: Organize information and locate specific values.

Games: Represent game boards, scores, and collections of game-related values.

Image processing: Store pixel values and image data.

Matrix calculations: Perform mathematical operations using two-dimensional arrays.

Algorithm development: Implement fundamental data structures and algorithms.

Frequently Asked Questions (FAQs)

1. What are array programs in Java?

Array programs in Java are programs that use arrays to perform operations such as printing elements, calculating sums, finding minimum and maximum values, searching, sorting, and reversing.

2. How do you print an array in Java?

You can print an array using a loop or the Arrays.toString() method.

import java.util.Arrays;

int[] arr = {10, 20, 30};

System.out.println(Arrays.toString(arr));

Output:

[10, 20, 30]

3. How do you find the largest element in an array?

Initialize a variable with the first element and compare it with every remaining element. Update the variable whenever a larger value is found.

4. How do you sort an array in Java?

For primitive arrays, use the Arrays.sort() method to arrange elements in ascending order.

import java.util.Arrays;

int[] arr = {30, 10, 20};

Arrays.sort(arr);

System.out.println(Arrays.toString(arr));

Output:

[10, 20, 30]

5. Are arrays fixed in size in Java?

Yes. The size of an array is fixed when the array is created. If you need a collection that can grow or shrink, consider using an ArrayList.

6. What is the difference between an array and an ArrayList?

An array has a fixed length, while an ArrayList can grow or shrink as elements are added or removed. Arrays can store primitive values directly, whereas ArrayList uses reference types and wrapper classes for primitive values.

Conclusion

Array programs in Java are essential for understanding how to store, access, and manipulate collections of values. By practicing common examples such as finding the sum, calculating the average, searching, sorting, reversing, copying, and removing duplicates, beginners can strengthen their programming skills.

These examples also provide a foundation for learning data structures and algorithms. Regular practice with Java arrays helps learners develop logical thinking and prepares them to solve more complex programming problems.