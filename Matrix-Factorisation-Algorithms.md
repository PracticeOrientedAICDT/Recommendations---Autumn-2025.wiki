Here we explore differences between Matrix Factorisation algorithms

## Basics of Matrix Factorisation
"Matrix Factorization (MF) is a model-based CF technique that has gained popularity due to its ability to deal with large, sparse datasets effectively. It works by decomposing the user-item interaction matrix into the product of two lower-dimensional matrices." [[1](https://medium.com/@eliasah/deep-dive-into-matrix-factorization-for-recommender-systems-from-basics-to-implementation-79e4f1ea1660)]

"Advantages of Matrix Factorization:
1. Handles sparsity well
2. Performs dimensionality reduction
3. Can provide interpretable latent factors

Challenges and Considerations:
1. Cold start problem for new users or items
2. Requires careful hyperparameter tuning
3. Can be computationally intensive for very large datasets
" [[1](https://medium.com/@eliasah/deep-dive-into-matrix-factorization-for-recommender-systems-from-basics-to-implementation-79e4f1ea1660)]

Process:
1) Dataset is formatted into a large, sparse user-item matrix R
2) A MF algorithm is used to factorise two smaller matrices U (user matrix) and V (item matrix) which when combined approximate R 
> R ~ U . V

## Different algorithms 

### Non-Negative Matrix Factorisation (NMF)
Factorises R by requiring that R, U and V all have no negative elements. 

Process [[2](https://www.geeksforgeeks.org/machine-learning/non-negative-matrix-factorization/)]:
1. Initialization: Start with random non-negative values for U and V.
2. Iterative Update: Modify W and H to minimize the difference between R and U x V.
3. Stopping Criteria: The process stops when either the reconstruction error stabilizes or a set number of iterations is reached.

### Alternating Least Squares (ALS)
Works by alternating between optimising the item matrix (V) and the user matrix (U), while fixing the other matrix, until convergence is reached. [[1](https://medium.com/@eliasah/deep-dive-into-matrix-factorization-for-recommender-systems-from-basics-to-implementation-79e4f1ea1660)] [[8](https://web.stanford.edu/~rezab/classes/cme323/S15/notes/lec14.pdf)]

### Singular Value Decomposition (SVD)

TBC

## SKlearn NMF 

Refs: 
* SKLearn NMF documentation [[3](https://scikit-learn.org/stable/modules/decomposition.html#nmf)]
* SKLearn NMF user guide [[4](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.NMF.html)]
* SKLearn NMF based on: [[5](https://www.jstage.jst.go.jp/article/transfun/E92.A/3/E92.A_3_708/_article)] and [[6](https://direct.mit.edu/neco/article-abstract/23/9/2421/7699/Algorithms-for-Nonnegative-Matrix-Factorization?redirectedFrom=fulltext)]

Uses a Coordinate Descent solver [[7](https://www.researchgate.net/publication/220241471_Fast_Local_Algorithms_for_Large_Scale_Nonnegative_Matrix_and_Tensor_Factorizations)] and frobenius beta loss (i.e. the divergence between R and U.V) [[6](https://direct.mit.edu/neco/article-abstract/23/9/2421/7699/Algorithms-for-Nonnegative-Matrix-Factorization?redirectedFrom=fulltext)] to minimise by default. This minimisation is done using an alternating (ALS like??) approach according to the documentation [[3](https://scikit-learn.org/stable/modules/decomposition.html#nmf)].



