The build tool has three different methods for users to input partial rankings: List Comparison, Categorical Comparison and Pairwise Comparison. Since the ranking script works only on a list of pairwise data, to adhere to the format, outputs from both List Comparison and Categorical Comparison are converted to the output of Pairwise Comparison.

## List Comparison

In List Comparison, users have to input a linear list of items in the order of decreasing preference. Suppose a user inputs a list of A, B, and C. In the Pairwise Comparison, it is equivalent to -

User prefers A over B.

User prefers A over C.

User prefers B over C.

So generally, for [O1, O2, … , On] where Oi means ith item in the list and n > 0, there are (n2-n)/2 numbers of pairs generated. This method reduces the amount of data users would input in a Pairwise Comparison method in an order of 2. 

## Categorical Comparison

In Categorical Comparison, users have to input items in three discrete buckets: high, medium, and low preference. One fundamental distinction between List Comparison and Categorical Comparison is that in Categorical Comparison, the order of items within each group does not imply preference. Suppose a user inputs A and B in high preference; P and Q in medium preference; X and Y in low preference. In the pairwise level, it is equivalent to -

User prefers A over P

User prefers A over Q

User prefers A over X

User prefers A over Y

User prefers B over P

User prefers B over Q

User prefers B over X

User prefers B over Y

User prefers P over X

User prefers P over Y

User prefers Q over X

User prefers Q over Y

So generally, users input partial ranking over a set of items {O1, O2, … , On} but not for every (Oi, Oi+1) pair. Therefore, Categorical Comparison is a compromise between the succinctness of List Comparison and the flexibility of Pairwise Comparison.

## Pairwise Comparison

In Pairwise Comparison, users explicitly input a list of pair. This approach gives users full control of comparing items in exchange for succinctness of the input.
