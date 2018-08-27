## MergeSort

* fastest alog O(nlog n) when compared to selection sort & insertion sort O(n^{2}).
* MergeSort completes makes a copy of array while sorting, belongs to divide & conqur method like binary search
* MergeSort also can be solved using recursive approach and iterative approach
* It involves of slipting the array sorting it and merging together 
* MergeSort takes 2 arrays which takes a lot of space to complete the sort 

Implementation Details 

pseudo code for merge sort 
  array A
  p - starting index position
  r - end index position
  q - mid point index position
  
  if(p < r) - start index p will be < than r 
  q = (p+r)/2 - finding midpoint of array index 
  mergeSort(A, p, q) - first half of array from p - midpoint q 
  mergeSort(A, q+1, r) - moving p to new midpoint q+1 to r end of another array 
  This spliting keeps happening until base case (merging) is satisfied 
  mergeSort(A, p, q, r) - Merging giving array A with all index p, q, r 
  this is where the merging happens once it is sorted 
  Overall the splitting takes place untill the array has a single slot because single slot means it is sorted and mergiing begins 
  Merging happens when base case is satisfied i.e (p<r) then sorts and places, this happens till all the arrays 
   have been sorted and merged finally we getting a complete array 
   animation for merge sort 
	https://upload.wikimedia.org/wikipedia/commons/c/cc/Merge-sort-example-300px.gif
