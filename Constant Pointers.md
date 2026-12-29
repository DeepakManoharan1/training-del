

# Constant Pointers 

const int *ptr → _Pointer to Constant_ const int *ptr → _Pointer to Constant_ 

## Pointer to constant 

- Think of a guest in a hotel who can move between rooms (change pointer) but can’t touch or change anything inside the room (can’t change value). 



- Can change pointer but can’t change the value 

- Eg -> const int *ptr 

## Example 

include <stdio.h> 

int main() { 

int a = 10; int b = 20; 



const int *ptr = &a;  // Pointer to constant 

// *ptr = 30;          // ❌ Error: Cannot modify the value pointed to ptr = &b;              // ✅ Allowed: Can change pointer to point elsewhere printf("Value pointed by ptr: %d\n", *ptr); return 0; 

} 

const int *ptr → _Pointer to Constant_ const int *ptr → _Pointer to Constant_ 

## Constant Pointer 

- Imagine a desk lamp screwed to one table (fixed pointer). You can change the bulb (modify value) but can’t move the lamp to another table (change address). 



- can’t change pointer but can change the value 

- Eg -> int *const ptr 

## Example 

#include <stdio.h> 

int main() { 

int a = 10; 



int b = 20; 

int *const ptr = &a;  // Constant pointer to int 

*ptr = 30;             // ✅ Allowed: Can modify the value 

// ptr = &b;     // ❌ Error: Cannot change the pointer itself 

printf("Modified value of a: %d\n", a); 

return 0; 

} 

const int *ptr → _Pointer to Constant_ const int *ptr → _Pointer to Constant_ 

const int *const ptr 

## Constant Pointer to Constant 

- A painting bolted to the wall behind glass : you can’t move it (change address) or paint over it (change value). 



- can’t change both pointer and the value 

- Eg -> const int *const ptr 

## Example 

#include <stdio.h> 

int main() { 



int a = 10; 

const int *const ptr = &a;  // Constant pointer to constant int // *ptr = 30;               // ❌ Error: Cannot modify the value // ptr = NULL;              // ❌ Error: Cannot change the pointer printf("Value pointed by ptr: %d\n", *ptr); 

return 0; 

} 



Thank you 

