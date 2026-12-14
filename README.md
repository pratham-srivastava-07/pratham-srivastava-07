```rust
R + W > N                          // quorum: every read sees the latest write
a → b  ⇒  C(a) < C(b)              // Lamport: causality orders clocks, not the reverse
L = λ · W                          // Little's law: queues don't lie
S(n) ≤ 1 / ((1 − p) + p/n)         // Amdahl: the serial part always wins
&mut T  ⊕  &T                      // aliasing XOR mutability
softmax(QKᵀ / √dₖ) · V             // attention, in one line
```
