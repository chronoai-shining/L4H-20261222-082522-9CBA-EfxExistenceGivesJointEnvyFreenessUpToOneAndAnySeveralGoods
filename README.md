# Existence of EFX allocations would give joint envy-freeness up to one good and up to any several goods

## Original statement

If every instance with a nonempty finite set $N$ of agents, a finite set $M$ of indivisible goods and nonnegative additive valuations admits an EFX allocation, then for every integer $k\ge 2$ every such instance admits a complete allocation that is simultaneously EF1 and EF$k$X.

## Source or original work

Georgios Amanatidis, Anna Korfiati, Spyridon Matiatos and Alexandros A. Voudouris, arXiv 2612.02868 version 1, Section 6, Conclusion, third paragraph, page 24.

## Definitions and assumptions

Each $v_i$ is additive, $v_i(T)=\sum_{g\in T}v_i(g)$ with real $v_i(g)\ge 0$. A complete allocation partitions $M$ into pairwise disjoint bundles $X_i$, some possibly empty. $X$ is EF1 if for all $i,j\in N$ with $X_j\ne\emptyset$ there is $g\in X_j$ with $v_i(X_i)\ge v_i(X_j\setminus\{g\})$. $X$ is EF$k$X if for all $i,j\in N$ and every $D\subseteq X_j$ with $|D|=\min\{k,|X_j|\}$ we have $v_i(X_i)\ge v_i(X_j\setminus D)$, where goods of value zero to agent $i$ may belong to $D$. EFX is EF$k$X with $k=1$, as in Definition 2.1.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6, Conclusion, third paragraph

https://arxiv.org/pdf/2612.02868v1

Paper 6b2a254fc055d8e48efa9a53 / 3 / s6p3

SHA-256: 6e138cba9e3a9656870e4155ba87fe85ae40e856b172c07a79f16401132e11b5

Page 24, Section 6, Conclusion, third paragraph, second sentence, existence of EFX allocations would settle the question positively

The existence of EFX allocations would settle this question positively, but the question may be easier.
