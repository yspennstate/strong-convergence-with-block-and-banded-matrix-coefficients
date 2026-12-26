# Strong convergence with block and banded matrix coefficients

Zenodo: [doi:10.5281/zenodo.25627188](https://doi.org/10.5281/zenodo.25627188) (all versions).

Yitzchak Shmalo

Independent GUE matrices or Haar unitaries X^N of size N converge strongly to a free family x: the norm of P(X^N)
tends to the norm of P(x) for every noncommutative polynomial P. Chen, Garza-Vargas and van Handel proved this for
polynomials of bounded degree whose matrix coefficients have dimension exp(o(N)), and it can fail at dimension
exp(cN^2) for every c > 0. What happens in between is a question of Pisier.

The paper shows that the total dimension is not the obstruction.

- Strong convergence holds when the coefficients are block diagonal with exp(o(N^2)) different blocks of size exp(o(N)).
- If the blocks have size o(N), it holds for any number of blocks, uniformly over all coefficients.
- It fails in general for exp(cN^2) blocks of size delta N.
- The positive results also hold for band matrices whose width satisfies the condition on the block size.
- A polynomial with coefficients of dimension exp(o(N)) that is chosen after X^N is seen can violate strong convergence
  only if the choice carries information of order N^2 about X^N.

The case of a general irreducible family of dimension exp(N^a), 1 < a < 2, remains open.

## Contents

- `paper.tex`, [`paper.pdf`](paper.pdf): the paper. No programs were used.
