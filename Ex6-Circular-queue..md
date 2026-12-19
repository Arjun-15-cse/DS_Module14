# EX 6 Delete an Element at a Given Position in an Array.
## DATE: 31-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to delete an element from a given position (index) in an array, shift the remaining elements to the left, and print the updated array.

## Algorithm
1. Start the program and import `Scanner`.
2. Read `n`, the size of the array.
3. Allocate an integer array `array` of size `n` and read its elements.
4. Read `pos`, the index of the element to delete.
5. Shift elements left from `pos` to `n - 2` using `array[i] = array[i + 1]`.
6. Print the first `n - 1` elements separated by spaces.
7. Close the `Scanner` and stop.

## Program:
```java
/*
Program to delete an element from a given position in an array
*/
import java.util.Scanner;

public class DeleteAtPosition {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();
        int[] array = new int[n];
        for (int i = 0; i < n; i++) {
            array[i] = scanner.nextInt();
        }
        int pos = scanner.nextInt();
        //Type your code here
        for (int i = pos; i < n - 1; i++) {
            array[i] = array[i + 1];
        }
        for (int i = 0; i < n - 1; i++) {
            System.out.print(array[i] + " ");
        }
        scanner.close();
    }
}
```
## output:

<img width="1001" height="274" alt="image" src="https://github.com/user-attachments/assets/c9f4b274-0607-40bc-8967-5cf4c2e78a11" />

## result:
Thus, the Java program to delete an element from a given position in an array is implemented successfully.
