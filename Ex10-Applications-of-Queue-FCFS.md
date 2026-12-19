# EX 10 Replace Strings Starting With A or a Using ListIterator.
## DATE: 16-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program that reads `n` strings into a `List<String>`, uses a `ListIterator` to replace every string starting with `'A'` or `'a'` with `"Replaced"`, and prints the updated list.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read integer `n` using `Scanner` and consume the trailing newline with `sc.nextLine()`.
3. Create an `ArrayList<String>`, split the next input line by `" "`, and add the first `n` elements to the list.
4. Obtain a `ListIterator<String>` from the list.
5. While `it.hasNext()`, read the next string `s`; if `s.startsWith("A") || s.startsWith("a")`, call `it.set("Replaced")`.
6. Print `list` and stop the program.

## Program:
```java
/*
Program to replace strings starting with 'A' or 'a' with "Replaced" using ListIterator
*/
import java.util.*;

public class ReplacePatternWithListIterator {
    public static void main(String[] args) {
        //Type your code here
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        sc.nextLine();
        List<String> list = new ArrayList<>();
        String[] arr = sc.nextLine().split(" ");
        for (int i = 0; i < n; i++) {
            list.add(arr[i]);
        }
        ListIterator<String> it = list.listIterator();
        while (it.hasNext()) {
            String s = it.next();
            if (s.startsWith("A") || s.startsWith("a")) {
                it.set("Replaced");
            }
        }
        System.out.println(list);
    }
}
```
## output:

<img width="955" height="228" alt="image" src="https://github.com/user-attachments/assets/4b971e92-3599-4584-b1d0-93d96d7aa282" />

## result:
Thus, the Java program to replace strings starting with 'A' or 'a' using ListIterator is implemented successfully.
