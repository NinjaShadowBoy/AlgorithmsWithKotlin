# Algorithms with Kotlin

My implementations of classic sorting and searching algorithms in Kotlin, written while practicing generics and extension functions. Most functions extend comparable arrays (for example `fun <E: Comparable<E>> Array<E>.quickSort()`), so they work on numbers, strings, or any `Comparable` type. Each file has its own `main()` demo.

| File | Algorithm | Average time |
| --- | --- | --- |
| `Bubble sort.kt` | Bubble sort | O(n^2) |
| `Selection sort.kt` | Selection sort | O(n^2) |
| `Insertion sort.kt` | Insertion sort | O(n^2) |
| `Merge sort.kt` | Merge sort | O(n log n) |
| `Quick sort.kt` | Quick sort (Lomuto partition) | O(n log n) |
| `Heap sort.kt` | Heap sort | O(n log n) |
| `Linear search.kt` | Linear search | O(n) |
| `Binary search.kt` | Binary search (sorted array) | O(log n) |

## Run one

Open the folder in IntelliJ IDEA and run the `main()` next to any file, or use `kotlinc` from the terminal:

```bash
kotlinc "Quick sort.kt" -include-runtime -d quicksort.jar
java -jar quicksort.jar
```

The `out/` folder is just compiled IntelliJ output.
