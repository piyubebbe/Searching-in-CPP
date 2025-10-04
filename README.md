# Implementation of Searching in C++

**Aim:** To study and implement searching in C++  
**Software:** Mingw C/C++ compiler, VS Code, online C++ compiler  

---

## Program 1: Binary Search

### Theory with Explanation

- Binary Search is a fast divide-and-conquer algorithm for searching in sorted arrays.
- It repeatedly divides the search interval in half.
- The middle element is compared with the target value.
- If the middle matches the target, the search ends successfully.
- If the target is smaller, the search continues in the left half.
- If the target is larger, the search continues in the right half.
- Time complexity is \(O(\log n)\), making it efficient for large datasets.
- Space complexity is \(O(1)\) for iterative implementation.
- The array must be sorted before applying binary search.
- It is deterministic and always finds the target if present.

#### Algorithm

1. Start
2. Accept the number of elements from the user.
3. Input all elements into a vector.
4. Sort the vector in ascending order.
5. Display the sorted array.
6. Prompt the user to enter the target element.
7. Initialize `start` and `end` pointers to the beginning and end of the array.
8. Calculate the middle index.
9. If the middle element equals the target, return its index.
10. If the target is smaller, update `end` to `middle - 1`.
11. If the target is larger, update `start` to `middle + 1`.
12. Repeat steps 8–11 until `start > end`.
13. If not found, return `-1`.
14. Ask the user if they want to search for another element.
15. Repeat the process based on user input.
16. End

---

## Program 2: Linear Search

### Theory with Explanation

- Linear Search is a simple technique to find an element by checking each element sequentially.
- It works on both sorted and unsorted arrays.
- If a match is found, the index is returned immediately.
- If no match is found after scanning all elements, it returns `-1`.
- Time complexity is \(O(n)\) in worst and average cases.
- Best case is \(O(1)\) when the element is at the beginning.
- Space complexity is \(O(1)\) since no extra memory is used.
- Easy to implement and understand.
- Suitable for small datasets or when sorting is not feasible.

#### Algorithm

1. Start
2. Define the array or list of elements.
3. Set the target element to be searched.
4. Start from the first element of the array.
5. Compare each element with the target.
6. If a match is found, return the index.
7. If no match is found by the end, return `-1`.
8. Display whether the element was found or not.
9. Repeat for additional search queries if needed.
10. End

---

## Conclusion

The binary and linear search implementations showcase two fundamental techniques for searching elements in arrays. Binary search is efficient, operating in logarithmic time, but requires a sorted array and is ideal for large datasets and performance-critical applications. Linear search is simpler, scans elements sequentially, and works on both sorted and unsorted arrays, making it suitable for small or unsorted data. Together, these programs highlight the trade-off between speed and flexibility. Understanding both equips programmers with versatile searching tools, reinforcing core algorithmic thinking and the importance of selecting the right strategy based on the data structure.
