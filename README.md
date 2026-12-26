# Prime concatenations with a fixed right Mersenne number

## Original statement

For $t\ge1$ let $M_t=2^t-1$ and let $d_t$ count its decimal digits. For positive integers $k,j$ put $C(k,j)=M_k\,10^{d_j}+M_j$. Neither $M_k$ nor $M_j$ needs to be prime.

For every fixed positive integer $j$ with $4\nmid j$, are there infinitely many positive integers $k$ for which $C(k,j)$ is prime?

## Source or original work

In November 2024 Robert Israel conjectured in OEIS A378288 that each positive exponent not divisible by four occurs in infinitely many rows.

## Definitions and assumptions

For each positive integer $t$ put $M_t=2^t-1$. Write $M_j$ immediately after $M_k$ in decimal without leading zeros. The exponents $k,j$ are positive integers. Neither block is required to be prime.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Robert Israel on prime concatenations of two Mersenne numbers

https://raw.githubusercontent.com/oeis/oeisdata/539e9c691cf8155b3c1aee211f57bd15f6acab75/seq/A378/A378288.seq

Paper 6b2fe65d35b898f669a2caa6 / 3 / root

SHA-256: accef178e510e682f41a4b141cbc23c9d96bc92aa1f61143442c596c749205e7

Robert Israel, OEIS A378288, revision twenty-four, lines five through eight, second clause of the conjecture on line eight, infinitely many rows containing a given value.

%N A378288 Array read by antidiagonals: row k consists of the positive integers j for which the concatenation of 2^k - 1 and 2^j - 1 is prime.
%C A378288 No terms are divisible by 4.
%C A378288 All terms in row k are coprime to k.
%C A378288 Conjecture: all rows have infinitely many terms, and all positive integers not divisible by 4 appear in infinitely many rows.
