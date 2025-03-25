# Arrays

Let's begin with a review of arrays. If you're already familiar with them, feel free to skip this section. I'll explain the fundamentals for those new to Java or its basics.

**What is an Array?**

In simple terms, an array is a container (data structure) object that holds a fixed number of values (elements) of the same (data) type. Similar to how we use containers at home, such as lunch boxes or drinking glasses, arrays store elements (e.g., integers, strings). Just like these containers have a fixed capacity, an array's capacity is defined when it's created. This fixed size is crucial as it determines the amount of memory allocated to the array.

```java
// Declaration: Declares an integer array named 'myArray'.
int[] myArray;

// Initialization: Allocates memory for 10 integers.
myArray = new int[10];

// Populating the array with values using a loop.
for (int i = 0; i < myArray.length; i++) {
    myArray[i] = i + 1; // Assigns values from 1 to 10.
}

//Alternative initialization, when values are known.
int[] myArray2;
myArray2 = new int[]{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

//Simplified initialization.
int[] myArray3 = new int[]{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

```

In essence, an array is a data structure with a predetermined size, capable of storing elements of the same data type. Each element in the array is accessed using an index, starting from 0. For example, in `myArray3`, the value 1 is at index 0, 2 is at index 1, and so on.

With this basic understanding of array declaration, initialization, and indexing, we can move on to smali part now.
