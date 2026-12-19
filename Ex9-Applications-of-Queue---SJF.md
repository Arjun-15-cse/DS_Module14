# EX 9 Set Intersection Using HashSet.
## DATE: 17-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program that reads two sets of integers into two `HashSet<Integer>` collections, finds and prints their common elements (intersection), or prints `No Common Elements` if there are none.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read integer `n` and insert `n` elements into `set1` (`HashSet<Integer>`).
3. Read integer `m` and insert `m` elements into `set2` (`HashSet<Integer>`).
4. Compute the intersection by retaining elements of `set1` present in `set2` (e.g., `set1.retainAll(set2)`).
5. If the resulting set is empty, print `No Common Elements`; otherwise, print the elements space-separated.
6. Stop the program.

## Program:
```java
/*
Program to find the intersection of two integer sets using HashSet
*/
import java.util.*;

public class SetIntersection {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        Set<Integer> set1 = new HashSet<>();
        for (int i = 0; i < n; i++) {
            set1.add(sc.nextInt());
        }

        int m = sc.nextInt();
        Set<Integer> set2 = new HashSet<>();
        for (int i = 0; i < m; i++) {
            set2.add(sc.nextInt());
        }

        set1.retainAll(set2);

        if (set1.isEmpty()) {
            System.out.println("No Common Elements");
        } else {
            boolean first = true;
            for (int val : set1) {
                if (!first) System.out.print(" ");
                System.out.print(val);
                first = false;
            }
            System.out.println();
        }
    }
}
```
## output:

<img width="285" height="188" alt="image" src="https://github.com/user-attachments/assets/33d860c9-dcb9-42c1-a5fb-e821111449fb" />

## result:
Thus, the Java program to find the common elements of two sets using HashSet is implemented successfully.
