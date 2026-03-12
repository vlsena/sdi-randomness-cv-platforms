# sdi-randomness-cv-platforms
Numerical codes for semi-device-independent randomness certification on discretized continuous-variable platforms using Fock-subspace dimension assumptions.


> **Semi-device-independent randomness certification on
> discretized continuous-variable platforms**
> Moisés Alves, Vitor L. Sena, Santiago Zamora, Tailan S. Sarubi,
> A. de Oliveira Junior, Alexandre B. Tacla, Rafael Chaves
> arXiv:2511.05672

## Repository structure

| Folder | Contents |
|--------|----------|
| `inequality_optimizations_and_efficiencies/` | SDP optimizations of dimension witnesses for homodyne, displacement, and combined measurements in the (2,3,2), (2,3,3), and (2,4,2) PAM scenarios |
| `min_entropy_optimizations/` | Min-entropy and guessing probability computations for the (2,3,3) scenario with the tilted S₃ witness |
| `Free_reference_frames/` | Numerical analysis of dimension-witness violations over Euler-angle parameterized reference frames |

## Dependencies

- Python 3.x
- [CVXPY](https://www.cvxpy.org/) or equivalent SDP solver
- NumPy, SciPy, Matplotlib
- Jupyter Notebook

## Citation

If you use this code, please cite:
[arXiv:2511.05672]
