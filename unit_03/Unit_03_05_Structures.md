# 3.5 Structures in C

A **structure** (`struct`) is a user-defined data type that groups related values under one name. The members of a structure may have different data types. For example, a record for an Indian heritage site can contain a name (`char` array), a state (`char` array), and a visitor count (`int`).

A structure is useful when several variables describe one object. It keeps those variables together and makes a program easier to read and manage.

## Structure Syntax

```c
struct StructureName {
    member_type member_name;
    member_type member_name;
};
```

For example:

```c
struct HeritageSite {
    char name[30];
    char state[30];
    int visitors;
};
```

This declaration defines a new type named `struct HeritageSite`. It does not create a structure variable. A variable is declared separately:

```c
struct HeritageSite site;
```

## Declaration and Initialization

A structure can be declared and initialized in several ways:

```c
#include <stdio.h>

struct HeritageSite {
    char name[30];
    char state[30];
    int visitors;
};

int main(void) {
    struct HeritageSite site1 = {"Jhansi Fort", "Uttar Pradesh", 1200};
    struct HeritageSite site2 = {"Sanchi Stupa", "Madhya Pradesh", 900};
    struct HeritageSite site3 = {0};

    printf("%s, %s: %d visitors\n",
           site1.name, site1.state, site1.visitors);
    printf("%s, %s: %d visitors\n",
           site2.name, site2.state, site2.visitors);

    return 0;
}
```

An initializer assigns values in member declaration order. `{0}` initializes all members of `site3` to zero or `NULL`, as appropriate for their types.

Members can also be initialized one at a time or by assigning values from input:

```c
struct HeritageSite site;

site.visitors = 1200;
printf("%d\n", site.visitors);
scanf("%29s", site.name);
```

Use `%29s` with a character array of size 30 to limit input and avoid overflowing the array. `scanf("%29s", site.name)` reads one word; use `fgets()` when the name contains spaces.

## Defining and Using a Structure

Define a structure with the `struct` keyword. Use the dot operator (`.`) to access or change a member:

```c
#include <stdio.h>

struct HeritageSite {
    char name[30];
    char state[30];
    int visitors;
};

int main(void) {
    struct HeritageSite site = {"Jhansi Fort", "Uttar Pradesh", 1200};

    printf("Heritage site: %s\n", site.name);
    printf("State: %s\n", site.state);
    printf("Visitors today: %d\n", site.visitors);

    site.visitors = 1250;
    printf("Updated visitor count: %d\n", site.visitors);

    return 0;
}
```

**Output:**

```text
Heritage site: Jhansi Fort
State: Uttar Pradesh
Visitors today: 1200
Updated visitor count: 1250
```

`struct HeritageSite` is the structure type. The variable `site` has three members: `name`, `state`, and `visitors`. The initializer supplies values in the same order as the member declarations.

## Using `typedef`

The `typedef` keyword gives a type an alternative name. It can make structure declarations shorter:

```c
typedef struct {
    char name[30];
    char state[30];
    int visitors;
} HeritageSite;

HeritageSite site = {"Konark Sun Temple", "Odisha", 1800};
```

Here, `HeritageSite` is the short name, while `struct` is not required when declaring a variable. This form is a common C style.

The same effect can also be written with a separate `typedef`:

```c
struct HeritageSite {
    char name[30];
    char state[30];
    int visitors;
};

typedef struct HeritageSite HeritageSite;
HeritageSite site;
```

At first, it is useful to understand both forms and use whichever your course requires.

## Structure Arrays

An array of structures is useful for storing several records of the same type:

```c
#include <stdio.h>

struct HeritageSite {
    char name[30];
    int visitors;
};

int main(void) {
    struct HeritageSite sites[] = {
        {"Jhansi Fort", 1200},
        {"Sanchi Stupa", 900},
        {"Konark Sun Temple", 1800}
    };
    int count = sizeof(sites) / sizeof(sites[0]);

    for (int i = 0; i < count; i++) {
        printf("%s: %d visitors\n",
               sites[i].name, sites[i].visitors);
    }

    return 0;
}
```

**Output:**

```text
Jhansi Fort: 1200 visitors
Sanchi Stupa: 900 visitors
Konark Sun Temple: 1800 visitors
```

Use an index to select a structure, then use the dot operator to select a member:

```c
sites[0].visitors = 1250;
```

## Nested Structures

A structure can contain another structure when a record has subparts. For example, a student record can contain an address record:

```c
#include <stdio.h>
#include <string.h>

struct Address {
    char city[30];
    int pin_code;
};

struct Student {
    char name[30];
    int roll_number;
    struct Address address;
};

int main(void) {
    struct Student student;

    strcpy(student.name, "Aarav");
    student.roll_number = 101;
    strcpy(student.address.city, "Jhansi");
    student.address.pin_code = 284001;

    printf("Name: %s\n", student.name);
    printf("Roll number: %d\n", student.roll_number);
    printf("City: %s\n", student.address.city);
    printf("PIN code: %d\n", student.address.pin_code);

    return 0;
}
```

To access a member of the nested structure, follow the structure names from the outer record to the inner member. For example, `student.address.city` accesses `city`.

## Structures and Pointers

A pointer can refer to a structure variable:

```c
struct HeritageSite site = {"Jhansi Fort", "Uttar Pradesh", 1200};
struct HeritageSite *site_pointer = &site;
```

With a structure pointer, use the arrow operator (`->`) to access a member:

```c
printf("%s\n", site_pointer->name);
printf("%d\n", site_pointer->visitors);
```

The arrow operator is shorthand for dereferencing and then using the dot operator:

```c
(*site_pointer).visitors
site_pointer->visitors
```

Both expressions access the `visitors` member of the structure pointed to by `site_pointer`.

## Passing Structures to Functions

A structure can be passed to a function by value or by address.

### Pass by Value

```c
void printSite(struct HeritageSite site) {
    printf("%s: %d visitors\n", site.name, site.visitors);
}
```

A copy of the structure is passed to the function. Changes made to `site` inside the function do not affect the original structure.

### Pass by Address

```c
void updateVisitors(struct HeritageSite *site, int count) {
    site->visitors = count;
}
```

The function receives the address of the original structure, so it can modify the original variable:

```c
updateVisitors(&mySite, 1250);
```

Passing by address is also more efficient for large structures.

## Copying and Assigning Structures

The assignment operator copies a structure variable member by member:

```c
struct HeritageSite site1 = {"Jhansi Fort", "Uttar Pradesh", 1200};
struct HeritageSite site2;

site2 = site1;
```

After the assignment, `site1` and `site2` contain the same member values. This is a copy. `site2 = site1` does not create a relationship between the two variables.

## Structures and Strings

Use string functions such as `strcpy()` to assign a string to a character array member:

```c
#include <string.h>

struct HeritageSite site;

strcpy(site.name, "Jhansi Fort");
```

Do not assign strings to character arrays with the assignment operator after declaration:

```c
site.name = "Jhansi Fort"; // Incorrect
```

The array name is not a modifiable variable in this context. `strcpy()` copies the characters, including the terminating `\0`, into the array.

## Structures, Pointers, and `sizeof`

The `sizeof` operator returns the number of bytes occupied by a structure or one of its variables:

```c
printf("%zu bytes\n", sizeof(struct HeritageSite));
printf("%zu bytes\n", sizeof(site));
```

Use `%zu` to print a value returned by `sizeof`. The exact size of a structure can include padding added by the compiler for efficient memory alignment, so do not assume that it is only the sum of the member sizes.

## Why Use Structures?

Separate variables can hold the site name, state, and visitor count, but a structure keeps related civic and cultural information together. A structure can also be used as the element type of an array when a program needs several site records.

## Common Mistakes

* Forgetting `struct` when declaring a variable (unless `typedef` was used).
* Using `.` with a structure pointer instead of `->`.
* Using `->` with an ordinary structure variable.
* Forgetting to initialize character arrays before printing them.
* Using an array size that is too small for input or output strings.
* Returning the address of a local structure variable that has gone out of scope.

## Key Points

* A structure groups related data that can have different types.
* Declare a structure type with `struct`.
* Use the dot operator to access a member, for example `site.visitors`.
* Use `typedef` to create a shorter structure type name.
* Arrays of structures store several records of the same type.
* A structure member can be another structure.
* Use `->` for a member of a structure pointer.
* Structures can be passed to functions by value or by address.
* Structures can be copied by assignment.

## Practice Tutorials

1. Define a structure to store an employee's ID and name.
2. Read and print the values of one structure variable.
3. Create an array of three structure variables.
4. Write a function that returns the structure variable with the highest salary.
5. Create a nested structure for a student and that student's address.
6. Define a `struct HeritageSite` and print all its fields for one Indian site.
7. Store records for three Indian heritage sites in an array and display their details in table form.
8. Use a structure pointer and the `->` operator to update a student's marks.
9. Pass a structure to a function and print its members.
10. Pass a structure pointer to a function and modify one of its members.
11. Use `typedef` to create a short name for a `Student` structure.
12. Copy one structure variable into another and print both records.
13. Store records for five books using an array of structures. Find the book with the highest price.
14. Store a phone's brand, model, and battery percentage in a structure and print the record.

---

[Next topic: File handling in C](Unit_03_06_File_Handling.md)

## Related topics
- [1D array](Unit_03_01_1D_Array.md)
- [Array applications](Unit_03_02_Array_Applications.md)
- [Strings in C](Unit_03_03_Strings.md)
- [Pointers](Unit_03_04_Pointers.md)
- [Structures](Unit_03_05_Structures.md)
- [File handling](Unit_03_06_File_Handling.md)

---


[Back to syllabus](../README.md)
