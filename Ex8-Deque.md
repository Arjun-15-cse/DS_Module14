# EX 8 Reverse a Circular Singly Linked List.
## DATE: 17-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to create a circular singly linked list from user input, reverse its links while keeping it circular, and print the reversed list space-separated.

## Algorithm
1. Start the program and import `java.util.Scanner`.
2. Define a `Node` class with integer `data` and a `next` pointer.
3. Implement `createCircularList(Scanner scanner, int n)`:
   - If `n <= 0`, return `null`.
   - Create `head` from the first input integer and link the remaining `n - 1` nodes.
   - Set `current.next = head` to make it circular and return `head`.
4. Implement `reverseCircularList(Node head)`:
   - If `head == null` or `head.next == head`, return `head`.
   - Use `prev = null`, `curr = head`, and `first = head` to reverse pointers in a `do-while` loop until `curr` wraps back to `head`.
   - Set `first.next = prev` and return `prev` as the new head.
5. Implement `printCircularList(Node head)`:
   - If `head == null`, return.
   - Traverse once using a `do-while` loop, printing each node's `data` space-separated.
6. In `main`, read `n`, build the list, reverse it, print it, and stop.

## Program:
```java
/*
Program to reverse a circular singly linked list
*/
import java.util.Scanner;

public class ReverseCircularList {
    public static Node createCircularList(Scanner scanner, int n) {
        if (n <= 0) return null;
        Node head = new Node(scanner.nextInt());
        Node current = head;
        for (int i = 1; i < n; i++) {
            current.next = new Node(scanner.nextInt());
            current = current.next;
        }
        current.next = head;
        return head;
    }

    public static Node reverseCircularList(Node head) {
        if (head == null || head.next == head) return head;
        Node prev = null;
        Node curr = head;
        Node next;
        Node first = head;
        do {
            next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        } while (curr != head);
        first.next = prev;
        return prev;
    }

    public static void printCircularList(Node head) {
        if (head == null) return;
        Node current = head;
        do {
            System.out.print(current.data);
            current = current.next;
            if (current != head) System.out.print(" ");
        } while (current != head);
        System.out.println();
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();
        Node head = createCircularList(scanner, n);
        head = reverseCircularList(head);
        printCircularList(head);
    }
}

class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```
## output:

<img width="964" height="236" alt="image" src="https://github.com/user-attachments/assets/9d2c47ac-a3d8-4818-bae2-b518926600e1" />

## result:
Thus, the Java program to reverse a circular singly linked list is implemented successfully.
