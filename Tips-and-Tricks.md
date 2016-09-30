### For counters, transform into a rate **before** using any aggregate functions.

Why? Consider two series, `A: [1, 2, 3, 4, 0, 1, 2, 3]` and `B: [1, 2, 3, 4, 5, 6, 7, 8]`. If you transform into a rate first and then aggregate by sum, you will get a consistent rate of 1 for both series, save for a single `NaN` when `A` resets (since MQE can detect the counter reset). On the other hand, if you aggregate by sum first, you will get an incorrect rate when `A` resets.

In short, transforming into a rate first will ensure that your rate is always correct, even when the counter resets.