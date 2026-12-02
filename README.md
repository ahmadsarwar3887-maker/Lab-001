# Array Insertion at a Position

A C++ program that inserts an element into a fixed-capacity array at any valid position, shifting existing elements to make room.

## File
`1_insertion.cpp`

## How It Works
- The array has a fixed `CAPACITY` of 10; `size` tracks how many slots are actually used.
- `insertAt(arr, size, pos, value)`:
  1. Returns early with `Array is full` if `size == CAPACITY`.
  2. Returns early with `Invalid position` if `pos < 0` or `pos > size`.
  3. Shifts elements from the end down to `pos` one step to the right.
  4. Places `value` at `pos` and returns the new size (`size + 1`).
- `display()` prints the used elements and the current size.

## Demonstration in `main()`
Starting array: `10 20 30 40 50`
1. Insert 25 at index 2 (middle)
2. Insert 5 at index 0 (beginning)
3. Insert 60 at the end (`pos == size`)
4. Insert 99 at index 20 (invalid, rejected)

## Sample Output
```
Original:              10 20 30 40 50    (size = 5)
Insert 25 at index 2:  10 20 25 30 40 50    (size = 6)
Insert 5 at beginning: 5 10 20 25 30 40 50    (size = 7)
Insert 60 at end:      5 10 20 25 30 40 50 60    (size = 8)
Invalid position
```

## Complexity
- Time: O(n) worst case (inserting at the beginning shifts every element)
- Space: O(1) extra

## Compile & Run
```bash
g++ 1_insertion.cpp -o insertion
./insertion
```
