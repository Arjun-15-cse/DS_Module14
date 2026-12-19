# EX 6 Move All Zeroes to the End of an Array.
## DATE: 17-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to read `n` integers into an array, move all zeroes to the end while maintaining the order of non-zero elements, and display the final array.

## Algorithm
1. Start the program and import `java.util.Scanner`.
2. Read integer `n`, the size of the array.
3. Allocate an integer array `arr` of size `n` and read its `n` elements.
4. Initialize `j = 0` to track the index for the next non-zero element.
5. Loop `i` from `0` to `n - 1`: if `arr[i] != 0`, set `arr[j++] = arr[i]`.
6. While `j < n`, set `arr[j++] = 0` to fill the remaining positions with zeroes.
7. Print `"Array after moving zeroes to end:"` followed by all elements of `arr` separated by spaces.
8. Stop the program.

## Program:
```java
/*
Program to move all zeroes to the end of an array while maintaining order
*/
import java.util.Scanner;

public class MoveZeroesToEnd {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }
        int j = 0;
        for (int i = 0; i < n; i++) {
            if (arr[i] != 0) {
                arr[j++] = arr[i];
            }
        }
        while (j < n) {
            arr[j++] = 0;
        }
        System.out.println("Array after moving zeroes to end:");
        for (int i = 0; i < n; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```
## output:

<img width="953" height="245" alt="image" src="https://github.com/user-attachments/assets/e56d6add-1a98-405c-a3f1-e6b994e4ef52" />

## result:
Thus, the Java program to move all zeroes to the end of an array while maintaining the order of non-zero elements is implemented successfully.
