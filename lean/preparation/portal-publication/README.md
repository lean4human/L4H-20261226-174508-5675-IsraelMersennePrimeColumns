# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Prime concatenations with a fixed right Mersenne number

## Original statement

    For $t\ge1$ let $M_t=2^t-1$ and let $d_t$ count its decimal digits. For positive integers $k,j$ put $C(k,j)=M_k\,10^{d_j}+M_j$. Neither $M_k$ nor $M_j$ needs to be prime.
    
    For every fixed positive integer $j$ with $4\nmid j$, are there infinitely many positive integers $k$ for which $C(k,j)$ is prime?

## Source or original work

    In November 2024 Robert Israel conjectured in OEIS A378288 that each positive exponent not divisible by four occurs in infinitely many rows.

## Definitions and assumptions

    For each positive integer $t$ put $M_t=2^t-1$. Write $M_j$ immediately after $M_k$ in decimal without leading zeros. The exponents $k,j$ are positive integers. Neither block is required to be prime.
