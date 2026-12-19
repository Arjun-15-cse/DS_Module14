# EX 7 Calculate the Length of a Singly Linked List.
## DATE: 17-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to calculate the length of a singly linked list.

## Algorithm
1. Start the program and import `java.util.Scanner`.
2. Define a `ListNode` class with integer `data` and a `next` pointer.
3. Define `getLength(ListNode head)` to initialize `count = 0`, traverse the list while `current != null`, increment `count`, and advance `current = current.next`.
4. In `main`, read `n` (number of nodes); if `n <= 0` or no integer is present, print `0` and return.
5. Build the singly linked list from the next `n` integers.
6. Call `getLength(head)`, print the returned length, and stop.

## Program:
```java
/*
Program to calculate the length of a singly linked list
*/
import java.util.Scanner;

public class LinkedListLength {
    public static int getLength(ListNode head) {
        int count = 0;
        ListNode current = head;
        while (current != null) {
            count++;
            current = current.next;
        }
        return count;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        if (!scanner.hasNextInt()) {
            System.out.println(0);
            return;
        }
        int n = scanner.nextInt();
        if (n <= 0) {
            System.out.println(0);
            return;
        }
        ListNode head = new ListNode(scanner.nextInt());
        ListNode current = head;
        for (int i = 1; i < n; i++) {
            if (scanner.hasNextInt()) {
                current.next = new ListNode(scanner.nextInt());
                current = current.next;
            }
        }
        int length = getLength(head);
        System.out.println(length);
    }
}

class ListNode {
    int data;
    ListNode next;

    ListNode(int data) {
        this.data = data;
        this.next = null;
    }
}
```
## output:

<img width="964" height="252" alt="image" src="https://github.com/user-attachments/assets/04a00413-5081-471a-87c6-9a4375ed9277" />

## result:
Thus, the Java program to calculate the length of a singly linked list is implemented successfully.
