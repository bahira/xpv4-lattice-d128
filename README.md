# XPv4 D=128 on a lattice-sieve / CVP lifting

**Closest-vector search over 2^20 lattice points at D = 128**, with the XPv4
dual AABB/ball page hierarchy and a brute-force FP32 oracle.

127-d lattice points are lifted to 128 dims:

```
K_v = [ v , ||v||^2 ]
Q   = [ 2q, -1      ]
<Q,K_v> = 2<q,v> - ||v||^2 = ||q||^2 - ||q-v||^2
```

so the argmax is the closest lattice vector (CVP) and the softmax is the
Gaussian over lattice points. Points are indexed into pages of 256 and chunks
of 16; each block stores the float box `[L,U]`, the centroid `mu` and the exact
radius `R = max_v ||K_v - mu||`. Pruning uses

```
UB(B) = min( sum_d max(Q_d L_B[d], Q_d U_B[d]),  <Q,mu_B> + |Q| R_B )
```

Both terms are provably `>= max_v <Q,K_v>` (Hölder for the box, Cauchy-Schwarz
for the ball). Pages below `m_best - DP` contribute through their mean, chunks
below `m_best - DC` through theirs, the rest are evaluated exactly.

## Measured on this machine (i7-7660U, 2 cores, WSL Ubuntu, gcc 13.3)

```
Build+index: 1790.9 ms (D=128=127+norm, N=1048576, CVP lifting)
Brute force FP32: 287.3 ms  max=3245.28613 arg=123456 (needle=123456)
XPv4: 2.3 ms | hits=1/1 (arg=123456) | cos=1.000000 | dlogZ=0.00000 | chunks 16/65536 (0.024%)
Bound check (UB >= true max): 0 violations over 69632 blocks
exit 0
```

- **argmax exact**: XPv4 returns the same closest vector as the exhaustive scan.
- **Bound safety**: over all 4,096 pages and 65,536 chunks the bound never
  underestimates the true maximum (0 violations).
- **Pruning**: 0.024% of chunks opened (16 chunks, the needle's page).

## Honest limits

- The bounds are evaluated in exact FP32 real arithmetic. This is the XPv4
  *algebra* (dual bound + hierarchy), not the int8 quantized production kernel.
- `DP`/`DC` are heuristic pruning margins, not a fidelity guarantee. The needle
  dominates here, so `cos = 1.0` and `dlogZ = 0.0` to 6 decimals do not stress
  the mean-fallback approximation; lower `DP`/`DC` to expose it.
- The point set is integer prototypes plus `{-1,0,1}` perturbations, a local
  model of a lattice, not a basis-reduced lattice from a real sieving pipeline.
- One synthetic dataset. It is not a claim about a cryptographic lattice.

## Build and run

Linux or WSL (POSIX):

```bash
gcc -O3 -march=native xp_lattice_d128.c -o xp_lattice_d128 -lm
./xp_lattice_d128              # DP=20 DC=10
DP=5 DC=2 ./xp_lattice_d128     # tighter pruning
```

or `./run.sh` / `make run`.

## License

MIT.
