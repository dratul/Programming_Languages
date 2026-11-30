# 3.4 Introduction to Pointers in C

A **pointer** is a variable that stores the address of another variable. Pointers help explain how C refers to data in memory.

When a program declares an ordinary variable, memory is reserved for it:

```c
int marks = 85;
```

The variable `marks` has a value (`85`) and a memory address. A pointer stores that address:

```c
int *marks_pointer = &marks;
```

The related memory can be visualized as:

```text
Variable name:  marks              marks_pointer
Stored value:   85                 address of marks
Example address: 1000               2000
                   |                   |
                   +-------------------+
                       marks_pointer
                       stores 1000
```

The exact address depends on the computer and the way the program is run. In C, the address is not a fixed number such as `1000`.

## Address and Dereference Operators

* The address-of operator `&` gives the address of a variable.
* The dereference operator `*` accesses the value stored at the address in a pointer.
* The pointer itself contains an address, not the original value.

```c
#include <stdio.h>

int main(void) {
    int phone_battery_percent = 25;
    int *battery_pointer = &phone_battery_percent;

    printf("Phone battery percentage: %d%%\n", phone_battery_percent);
    printf("Address of battery value: %p\n", (void *)&phone_battery_percent);
    printf("Address stored in pointer: %p\n", (void *)battery_pointer);
    printf("Battery value through pointer: %d%%\n", *battery_pointer);

    return 0;
}
```

The address shown by `%p` depends on the computer and may change each time the program runs. The pointer refers to `phone_battery_percent`, so dereferencing it with `*battery_pointer` reads the value `25`.

If `battery_pointer` contains the address of `phone_battery_percent`, these expressions refer to the same variable:

```c
phone_battery_percent
*battery_pointer
```

Therefore, changing the value through the pointer also changes the original variable:

```c
*battery_pointer = 40;

printf("%d\n", phone_battery_percent); // 40
printf("%d\n", *battery_pointer);      // 40
```

## Declaring a Pointer

Write `*` with the pointer's type when declaring it:

```c
int *integer_pointer;
float *float_pointer;
char *character_pointer;
```

The pointer type indicates the type of value it can refer to. For example, an `int *` points to an `int`.

Use the correct pointer type for the variable:

```c
int count = 10;
int *count_pointer = &count;

float temperature = 27.5f;
float *temperature_pointer = &temperature;

char grade = 'A';
char *grade_pointer = &grade;
```

An `int *` stores an address, but it is declared to point to an `int`. C uses this type information when the pointer is dereferenced or moved to another element.

### Reading a Declaration

Read `int *battery_pointer` as:

```text
battery_pointer is a pointer to an int
```

The `*` means "pointer" in the declaration. It does not mean that dereferencing occurs at that point.

## Assigning and Reassigning Pointers

A pointer can be assigned the address of a compatible variable:

```c
int marks1 = 75;
int marks2 = 90;
int *pointer = &marks1;

printf("%d\n", *pointer); // 75

pointer = &marks2;
printf("%d\n", *pointer); // 90
```

Assigning a new address changes the variable to which the pointer refers. It does not copy the value or change the original value automatically.

## The Null Pointer

A pointer can be initialized to `NULL` when it does not currently refer to any object:

```c
int *pointer = NULL;
```

`NULL` is declared in standard headers such as `<stdio.h>`, `<stddef.h>`, and `<stdlib.h>`. A null pointer should not be dereferenced.

Before dereferencing a pointer, a program can check whether it is null:

```c
int *pointer = NULL;

if (pointer != NULL) {
    printf("%d\n", *pointer);
} else {
    printf("Pointer does not refer to a value.\n");
}
```

This simple check prevents accidental dereferencing of a pointer that has no valid target.

## Pointers and Arrays

The name of an array normally refers to the address of its first element. A pointer can therefore point to an array element:

```c
#include <stdio.h>

int main(void) {
    int temperatures[] = {25, 27, 29, 31};
    int *pointer = temperatures;

    printf("First element: %d\n", temperatures[0]);
    printf("Value through pointer: %d\n", *pointer);
    printf("Address of first element: %p\n",
           (void *)&temperatures[0]);
    printf("Address stored in pointer: %p\n",
           (void *)pointer);

    return 0;
}
```

`pointer = temperatures` and `pointer = &temperatures[0]` give the pointer the same address.

A pointer can also move to another array element using pointer arithmetic:

```c
int temperatures[] = {25, 27, 29, 31};
int *pointer = temperatures;

printf("%d\n", *(pointer + 0)); // 25
printf("%d\n", *(pointer + 1)); // 27
printf("%d\n", *(pointer + 2)); // 29
printf("%d\n", *(pointer + 3)); // 31
```

Pointer arithmetic uses the size of the pointed-to type. Since `pointer` is an `int *`, `pointer + 1` points to the next `int`, not the next individual byte.

Array subscripting is closely related to pointer arithmetic:

```c
temperatures[2] == *(temperatures + 2)
pointer[2] == *(pointer + 2)
```

Beginners can usually use array notation to make loops easier to read.

## Pointers in Loops

Pointer arithmetic can be used to visit array elements:

```c
#include <stdio.h>

int main(void) {
    int rainfall[] = {10, 18, 15, 22, 17};
    int *pointer = rainfall;

    for (int i = 0; i < 5; i++) {
        printf("%d ", *(pointer + i));
    }
    printf("\n");

    return 0;
}
```

This loop prints:

```text
10 18 15 22 17
```

Do not move a pointer beyond the array boundary. Using an address outside the array or its valid element range can lead to undefined behavior.

## Pointers and Strings

A string literal can be assigned to a pointer to `const char`:

```c
const char *greeting = "Namaste";

printf("%s\n", greeting);
```

The `const` keyword indicates that the pointed-to characters should not be modified. If the text may need to be changed, use a character array:

```c
char message[] = "Namaste";
message[0] = 'J';

printf("%s\n", message); // Jamaste
```

For reading strings, remember that an array name can decay to a pointer to its first element:

```c
char city[30];
scanf("%29s", city); // No & before city
```

For more string operations, continue with [Strings in C](Unit_03_03_Strings.md).

## Passing Pointers to Functions

Ordinary function arguments are passed by value. A copy of the argument is provided to the function. To allow a function to change an original variable, pass its address:

```c
#include <stdio.h>

void updateBattery(int *battery) {
    if (*battery < 100) {
        *battery = *battery + 10;
    }
}

int main(void) {
    int battery_percent = 25;

    updateBattery(&battery_percent);
    printf("Battery: %d%%\n", battery_percent);

    return 0;
}
```

The call passes `&battery_percent`, and the function parameter `battery` receives that address. `*battery = *battery + 10` changes the original variable.

**Output:**

```text
Battery: 35%
```

### Returning More Than One Result

A function can use pointer parameters to update more than one value:

```c
void calculate(int a, int b, int *sum, int *difference) {
    *sum = a + b;
    *difference = a - b;
}
```

The caller provides addresses for the results:

```c
int total;
int difference;

calculate(20, 5, &total, &difference);

printf("Sum: %d\n", total);
printf("Difference: %d\n", difference);
```

## Swapping Two Values

A swap function cannot exchange two values if it receives only their values. It must receive their addresses:

```c
#include <stdio.h>

void swap(int *a, int *b) {
    int temporary = *a;
    *a = *b;
    *b = temporary;
}

int main(void) {
    int first = 10;
    int second = 20;

    printf("Before: first = %d, second = %d\n", first, second);
    swap(&first, &second);
    printf("After:  first = %d, second = %d\n", first, second);

    return 0;
}
```

**Output:**

```text
Before: first = 10, second = 20
After:  first = 20, second = 10
```

The `temporary` variable prevents the first value from being lost during the swap.

## `const` and Pointers

The position of `const` has different meanings:

```c
const int *pointer1 = &count;
int *const pointer2 = &count;
const int *const pointer3 = &count;
```

For beginners, the important cases are:

* `const int *p`: do not modify the integer through `p`.
* `int *const p`: the pointer `p` cannot be reassigned to another address.
* `const int *const p`: neither the pointed-to integer nor the pointer can be changed.

Pointer-to-constant is useful for read-only data:

```c
void printValue(const int *value) {
    printf("%d\n", *value);
}
```

This tells a reader and the compiler that the function does not intend to modify the pointed-to value.

## Important Safety Rules

* Initialize a pointer with the address of a valid variable before using it.
* Only dereference a pointer when it points to a valid object.
* Do not use an uninitialized pointer; it does not automatically point to a safe location.
* Set unused pointers to `NULL` when appropriate.
* Do not dereference `NULL`.
* Do not use a pointer to a local variable after the variable's function has returned.
* Do not move a pointer beyond the valid bounds of an array.
* Use the address-of operator `&` when passing an ordinary variable to a function that expects a pointer.

At this level, focus on addresses, dereferencing, arrays, strings, and passing pointers to functions. Advanced topics such as dynamic memory allocation are covered later.

## Common Mistakes

### Missing `&`

```c
int value = 10;
int *pointer = value; // Incorrect
```

A pointer requires an address:

```c
int *pointer = &value;
```

### Using `&` on a Pointer

This depends on the intended type. `&pointer` gives the address of the pointer variable, not the address stored in it:

```c
int *pointer = &value;

&pointer  // address of the pointer variable
pointer   // address of value
*pointer  // value of value
```

### Dereferencing an Uninitialized Pointer

```c
int *pointer;
*pointer = 10; // Unsafe
```

Initialize the pointer before dereferencing it:

```c
int value;
int *pointer = &value;
*pointer = 10;
```

### Confusing `p++` and `(*p)++`

The expressions have different meanings:

```c
p++    // moves p to the next object
(*p)++ // increments the value pointed to by p
```

This distinction is important when `p` is used as a pointer to an array element.

## Key Points

* A pointer stores an address.
* `&variable` obtains a variable's address.
* `*pointer` accesses the value at the address it stores.
* A pointer must normally be initialized before it is dereferenced.
* `NULL` indicates that a pointer does not refer to a valid object.
* Array names refer to the address of the first element.
* Pointer arithmetic advances according to the size of the pointed-to type.
* Pass an address to a function when the function must modify an original variable.
* Use `const` when a function or pointer is intended to be read-only.

## Practice Tutorials

1. Declare an integer and a pointer to it; print the address and value.
2. Modify an integer by assigning a value through its pointer.
3. Swap two integers using pointers.
4. Explain the result of using `*p++` and `(*p)++` for pointer `p`.
5. Write a function that updates both values returned through pointer parameters.
6. Declare an integer variable for a phone battery percentage and a pointer to it, then print the value and address of both.
7. Use a pointer to swap the values of two integers without using a third variable.
8. Make an array of five rainfall readings and print every element using pointer arithmetic.
9. Initialize a pointer to `NULL`, check it safely, and print an appropriate message.
10. Write a function that takes an array and its size as pointers or arguments and finds the largest value.
11. Pass a pointer to a function that increases a student's marks.
12. Declare `const char *` for a city name and print it.
13. Write a function that receives a pointer and prints all values between two array addresses.
14. Use pointer parameters to return both the sum and average of two numbers.

---

[Next topic: Structures](Unit_03_05_Structures.md)

## Related topics
- [1D array](Unit_03_01_1D_Array.md)
- [Array applications](Unit_03_02_Array_Applications.md)
- [Strings in C](Unit_03_03_Strings.md)
- [Pointers](Unit_03_04_Pointers.md)
- [Structures](Unit_03_05_Structures.md)
- [File handling](Unit_03_06_File_Handling.md)

---


[Back to syllabus](../README.md)
