# Zeckendorf representation and a new conjecture

Given this
[Zeckendorf representation](https://en.wikipedia.org/wiki/Zeckendorf%27s_theorem):

* Positive integers greater than 0 can be represented by one number or
  a sum of many distinct and non consecutive numbers from the
  Fibonacci sequence.
* The digital representation of an integer $n_i$ is made of bits where
  `1` is the presence of a Fibonacci number in the sum.
  * The rightmost and least significant bit has the value of 1
  * The second least significant bit has the value of 2
  * The third least significant bit has the value of 3 (=1+2)
  * The fourth least significant bit has the value of 5 (=2+3)
  * The positional value of each bit is: `... 34 21 13 8 5 3 2 1`
  * For example: `100011` is 13 + 2 + 1 = 16 (yes, an even number)

And based on the
[Collatz conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture),
here is a new rule for positive integer numbers, with $n_i$ in the
above Zeckendorf representation:

* $n_{i+1} = n_i >> 1$, if the least significant bit is `0`
  * Basically, it gets rid of the least significant bit `0`
  * For example: `110100 >> 1` becomes `11010`
* $n_{i+1} = n_i * 2$, if the least significant bit is `1`

For example, starting with $n_0=6$:

* $6$: `1001`, needs to `* 2`
* $12$: `10101`, needs to `* 2`
* $24$: `1000100`, needs to `>> 1`
* $15$: `100010`, needs to `>> 1`
* $9$: `10001`, needs to `* 2`
* $18$: `101000`, needs to `>> 1`
* $11$: `10100`, needs to `>> 1`
* $7$: `1010`, needs to `>> 1`
* $4$: `101`, needs to `* 2`
* $8$: `10000`, needs to `>> 1`
* $5$: `1000`, needs to `>> 1`
* $3$: `100`, needs to `>> 1`
* $2$: `10`, needs to `>> 1`
* $1$: `1`, needs to `>> 1`

The case of $n_0=1$:
* 1 * 2 = 2 => `10`
* `10 >> 1` = `1` => 1

## Conclusion

The above defined rule seems to always converge to 1. This has been tested with
all integers up to 65535, with the longest path with $n_0 = 51398$ (205
iterations, with a peak value of 388268).
