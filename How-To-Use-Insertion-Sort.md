## Insertion Sort
### Important Characteristics
1. It has one of the simplest implementations
2. It is efficient for smaller data sets, but very inefficient for larger list
3. Insertion Sort is adaptive, that means it reduces its total number of steps if given a partially sorted list, hence it increases its efficiency
4. It is better than Selection Sort and Bubble Sort algorithms
5. Its space complexity is less; Like Buble Sort, insertion sort also requires a single additional memory space
6. It is Stable, as it does not change the relative order of elements with equal keys
  
  Example:
      
    array = [3, 2, 4, 5, 6, 1]
    array = InsertionSort.order(array)
    puts array # Output:  [1, 2, 3, 4, 5, 6]
  
  Example:
      
    array = [3, 2, 4, 5, 6, 1]
    array = InsertionSort.order(array, :desc => true)
    puts array # Output: [6, 5, 4, 3, 2, 1]
  
  OR
  
  Example:
      
    array = [3, 2, 4, 5, 6, 1]
    insertion = InsertionSort.new(array)
    puts insertion.array # Output: [1, 2, 3, 4, 5, 6]
  
  Example:
      
    array = [3, 2, 4, 5, 6, 1]
    insertion = InsertionSort.new(array, :desc => true)
    puts insertion.array # Output: [6, 5, 4, 3, 2, 1]
  
  
  ### Get Time Complexity:
  
  Example:
      
    best = InsertionSort::TIME_COMPLEXITY_BEST
    worst = InsertionSort::TIME_COMPLEXITY_WORST
    average = InsertionSort::TIME_COMPLEXITY_AVERAGE