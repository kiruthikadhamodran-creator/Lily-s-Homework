Lily's Homework

Given an array of distinct integers, determine the minimum number of swaps required to transform it into a beautiful array.

A beautiful array minimizes:

i=1
∑
n−1
	​

∣A[i]−A[i−1]∣

This minimum is achieved when the array is sorted either in ascending or descending order.

Approach
Create the ascending sorted array.
Create the descending sorted array.
Compute the minimum swaps required to transform the original array into each target order.
Return the smaller swap count.
Swap Counting
Maintain a map from value → current index.
If an element is not in its target position, swap it with the element that should be there.
Update indices in the map after each swap.
Complexity
Time: O(n log n)
Space: O(n)
Example

Input:

4
2 5 3 1

Output:

2

Two swaps are sufficient to transform the array into a beautiful ordering.
