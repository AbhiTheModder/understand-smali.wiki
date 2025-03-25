# Arrays

Let's begin with a review of arrays. If you're already familiar with them, feel free to skip this section. I'll be explaining the fundamentals for those unfamiliar with Java or it's basics.

**What is an Array?**

In simple terms, an array is a container object that holds a fixed number of values of a single type. Similar to how we use containers at home, such as lunch boxes or drinking glasses, arrays store elements. Just like these containers have a fixed capacity, an array's capacity is defined when it's created. This fixed size is crucial as it determines the amount of memory allocated to the array.

```java
// Declaring an integer array (container)
int[] myArray;

// Defining the array's capacity to hold 10 integers
myArray = new int[10];

// Filling the array with values.
int[] myArray = {1, 2, 3, 4, 5};
```

In essence, an array is a data structure with a predetermined size, capable of storing elements of the same data type. Each element in the array is accessed using an index, starting from 0. For example, in `myArray`, the value 1 is at index 0, 2 is at index 1, and so on.

With this basic understanding of array declaration, initialization, and indexing, we can move on to smali part now.
