<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="Password cracking with practical quantum computing. A team study at RPI, spring 2025." width="100%"></picture>

**Can a quantum computer guess a password faster than a normal one?**
Five of us at RPI tested it in spring 2025. We ran Grover's search over a list of the 50 most common passwords, in simulation, and compared it with an ordinary dictionary attack.

**[Read the paper (PDF)](Password_Cracking_with_Practical_Quantum_Computing.pdf)** · **[Open the notebook](Quantum_Password_Cracking.ipynb)** · [Back to my profile](https://github.com/hargrh)

## What we found

| Attack | Result |
|---|---|
| Ordinary dictionary attack | 17.02 guesses on average over 10,000 simulated users (theory predicts 16.89) |
| Grover's search, 1 round | Right answer in 16% to 22% of runs, as reported in the paper |
| Grover's search, 6 rounds (the best number for this list) | Right answer in 98% to 100% of runs |
| Grover's search with noise, corrected back to zero noise | 85% to 94% across three test passwords. This is an estimate; the measured rates under noise were lower, as the chart shows |

<img src="docs/zne-qwerty.png" alt="Success rate falls as noise rises; the line fitted through the three measured points reaches 94.33% at zero noise." width="520">

*More noise means fewer right answers. Fitting a line through three noise levels and reading it at zero gives an estimate of the noise-free result: 94.33% for the password "qwerty".*

## How it works

1. **Build the list.** The 50 most common passwords from the RockYou leak, each stored as an unsalted SHA-1 hash.
2. **Give each password a number.** 50 entries are padded to 64, so 6 qubits can hold every position at once. A seventh qubit helps mark the answer.
3. **Search.** Grover's algorithm marks the target and boosts its odds each round. Six rounds is the best number for a list this size.
4. **Add noise.** The same circuit is run with error rates raised to 1x, 2x and 3x, then extended back to zero (zero-noise extrapolation). A three-qubit bit-flip code is included as a first step toward error correction.

## Limits

- **Simulation only.** Nothing here ran on a real quantum computer. The noise comes from a model.
- **The circuit does not compute SHA-1.** The target's position in the list is found by ordinary hashing first, and the circuit then searches for that position. It measures how well the search step holds up, which is a smaller claim than cracking a hash.
- **A tiny list.** 50 passwords. A classical computer checks that many instantly.
- **An old hash.** Unsalted SHA-1 only. Modern password hashes such as bcrypt and Argon2 were not tested.

## What is in this repo

| File | What it is |
|---|---|
| `Password_Cracking_with_Practical_Quantum_Computing.pdf` | The paper, 5 pages |
| `Quantum_Password_Cracking.ipynb` | The Grover circuits, the noise runs and the plots (Qiskit, written for Google Colab) |
| `FixedUserBenchmark.py` | The ordinary dictionary attack, averaged over 10,000 simulated users |
| `HashSetGenerator.py` | Builds the hashed password list that the benchmark reads |
| `ZipfChecker.py` | Checks how closely password popularity follows Zipf's law |
| `top50_alphanum.csv` | The 50 passwords and how often each appeared |

## Run it

**Quantum part:** open the notebook in Google Colab and run it top to bottom. The first cell installs Qiskit. Only the cell that loads a real machine's noise profile needs an IBM Quantum account; the rest runs without one.

**Classical part:**

```
python HashSetGenerator.py
python FixedUserBenchmark.py
```

## Team

Rafael Cenzano, Harry Hargreaves, Jason Kim, Timofey Tylik and Joshua Youngbar. Rensselaer Polytechnic Institute, January to May 2025.

Built on the model in Dürmuth et al., [*Towards Quantum Large-Scale Password Guessing on Real-World Distributions*](https://eprint.iacr.org/2021/1299.pdf).
