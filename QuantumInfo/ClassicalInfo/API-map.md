# Classical information theory

## Abstract (Alpha)

Classical information theory on finite alphabets is the base layer of the quantum information
library. A probability is a real number between zero and one, a distribution on a finite alphabet
assigns probabilities that sum to one, and a general notion of mixing expresses convex
combinations of probabilities, distributions and other convex data. On this footing the API
defines random variables with their expectation values, the surprisal of an outcome as the
negative logarithm of its probability, and the Shannon entropy of a distribution, measured in
nats, together with its basic bounds: it is nonnegative, concave, at most the logarithm of the
alphabet size, and equal to that logarithm for the uniform distribution. Discrete memoryless
channels act on strings symbol by symbol, codes are given by an encoder and a decoder, and the
von Neumann entropy of a quantum state is the Shannon entropy of its spectrum. Channel capacity
and Shannon's channel coding theorem are planned.

## Content (Alpha)

### Probabilities and mixtures

A probability is a real number in the unit interval. [1] Probabilities act on any type with a
notion of convex combination: mixing two objects with weight p gives the first object when p is
one and the second when p is zero. [2] The surprisal of an outcome is the negative logarithm of
its probability, valued in the extended nonnegative reals: an impossible outcome has infinite
surprisal and a certain one has none, surprisal strictly decreases as the probability grows, and
it identifies probabilities, in reverse order, with the extended nonnegative reals. [3]

### Distributions and random variables

A distribution on a finite alphabet assigns a probability to each symbol, with the probabilities
summing to one; such a distribution can only exist on a nonempty alphabet. [4] The point mass,
the uniform distribution, the product of two independent distributions and the coin on two
outcomes are provided; every distribution on two outcomes is a coin, and a distribution that
gives probability one to a symbol is the point mass on it. [5] Distributions are carried along a
relabelling of the alphabet [6] and can be mixed. [7] A random variable pairs a distribution with
a value for each symbol, and its expectation value is the convex combination of those values
weighted by the distribution; the expectation under a point mass is the value at that point, and
a nonnegative real random variable has a nonnegative expectation. [8]

### Shannon entropy

The entropy contributed by a single outcome of probability p is minus p times the natural
logarithm of p, so entropies here are measured in nats. It vanishes at zero and at one, is
nonnegative, is at most one over e, and is concave. [9] The Shannon entropy {1}{2} of a
distribution is the sum of these contributions over the alphabet, which equals the expected value
of minus the logarithm of the probability of the outcome. [10] It is nonnegative and concave
under mixtures of distributions, and it is at most the logarithm of the alphabet size. It
vanishes for a point mass, equals the logarithm of the alphabet size for the uniform distribution
and the binary entropy for a coin, and depends only on the collection of probabilities, not on
how the symbols are labelled. [11]

### Channels and codes

A discrete memoryless channel {2} assigns an output distribution to each input symbol and acts on
a string of input symbols independently, symbol by symbol, so that the output distribution of
the string is the product of the per-symbol ones. [12] A code consists of an encoder, from
messages to strings of channel inputs, and a decoder, from strings of channel outputs back to
messages; a fixed-length code is one whose output lengths depend only on input lengths. [13]
Block codes, which encode blocks of fixed size and whose decoder inverts the encoder in the
absence of noise, are recorded only informally. [TODO] The capacity of a memoryless channel and
Shannon's channel coding theorem {1}{2} are planned. [TODO]

### Use in quantum information

The von Neumann entropy of a quantum state is defined as the Shannon entropy of the state's
spectrum, and its nonnegativity, its bound by the logarithm of the dimension and its vanishing on
pure states are obtained from the corresponding statements above. [14]

## Lean References

1. QuantumInfo/ClassicalInfo/Prob.lean — `Prob`
2. QuantumInfo/ClassicalInfo/Prob.lean — `Mixable`, `Mixable.mix`, `Mixable.mix_one`,
   `Mixable.mix_zero`
3. QuantumInfo/ClassicalInfo/Prob.lean — `negLog`, `negLog_zero`, `negLog_one`,
   `negLog_strictAnti`, `negLogOrderIso`
4. QuantumInfo/ClassicalInfo/Distribution.lean — `ProbDistribution`, `normalized`, `nonempty`
5. QuantumInfo/ClassicalInfo/Distribution.lean — `constant`, `uniform`, `prod`, `coin`,
   `fin_two_eq_coin`, `constant_of_exists_one`
6. QuantumInfo/ClassicalInfo/Distribution.lean — `relabel`, `congr`
7. QuantumInfo/ClassicalInfo/Distribution.lean — `instMixable`
8. QuantumInfo/ClassicalInfo/Distribution.lean — `RandVar`, `expect_val`, `expect_val_constant`,
   `zero_le_expect_val`
9. QuantumInfo/ClassicalInfo/Entropy.lean — `H₁`, `H₁_zero_eq_zero`, `H₁_one_eq_zero`,
   `H₁_nonneg`, `H₁_le_exp_m1`, `H₁_concave`
10. QuantumInfo/ClassicalInfo/Entropy.lean — `Hₛ`, `Hₛ_eq_expect_val`
11. QuantumInfo/ClassicalInfo/Entropy.lean — `Hₛ_nonneg`, `Hₛ_concave`, `Hₛ_le_log_d`,
   `Hₛ_constant_eq_zero`, `Hₛ_uniform`, `Hₛ_coin`, `Hₛ_eq_of_multiset_map_eq`
12. QuantumInfo/ClassicalInfo/Channel.lean — `DMChannel`, `DMChannel.on_fin`,
   `DMChannel.on_list`
13. QuantumInfo/ClassicalInfo/Capacity.lean — `Code`, `FixedLengthCode`
14. QuantumInfo/Entropy/VonNeumann.lean — `Sᵥₙ`, `Sᵥₙ_nonneg`, `Sᵥₙ_le_log_d`,
   `Sᵥₙ_of_pure_zero`

## References

1. C. E. Shannon, "A Mathematical Theory of Communication", *Bell System Technical Journal* 27
   (1948), 379–423 and 623–656.
2. T. M. Cover and J. A. Thomas, *Elements of Information Theory*, 2nd ed., Wiley (2006),
   chapters 2 and 7.
