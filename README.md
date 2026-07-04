# Project 1: Password Strength Checker (Defensive Logic)
**Batch: 2026 | Industrial Training Kit | Powered by DecodeLabs**

## 🛡️ Project Overview
This project functions as a secure **Gatekeeper** tool designed from a defensive cybersecurity perspective. It evaluates user passwords against strict cryptographic policies using optimized, risk-mitigating Python logic.

## 🚀 Implemented Features & Security Logic

1. **Linear Time Complexity $\mathcal{O}(n)$ & Short-Circuit Execution**
   - Implemented standard string handling using C-optimized built-in `any()` constructs.
   - Avoided verbose manual loops to maintain maximum computational efficiency.

2. **Strict Gatekeeper Policies**
   - **Length Constraint:** Immediate failure for passwords shorter than 8 characters to prevent exponential brute-force vectors.
   - **Pattern Constraints:** Checks for the mandatory existence of Uppercase letters `[A-Z]`, Digits `[0-9]`, and Special Symbols.

3. **Advanced Vulnerability Mitigations**
   - **Timing Attack Prevention:** Used `hmac.compare_digest()` to enforce constant-time string comparisons, eliminating data leakage via execution time variances.
   - **RAM Trap (HINNOP) Mitigation:** Explicitly triggered Python's Garbage Collector (`gc.collect()`) after deleting the raw input to minimize residual plain-text data lingering in volatile memory (RAM Scraping defense).

## 🛠️ How to Run
1. Open terminal in the project directory.
2. Execute the script:
   ```bash
   python password_checker.py