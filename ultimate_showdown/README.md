# Performance Evaluation Report

## Overview
This report evaluates the execution performance of three different algorithmic approaches—**Divide and Conquer (DAC), Dynamic Programming (DP), and Greedy Algorithm**—in Kubernetes and Docker environments. The evaluation focuses on execution time efficiency in handling serialized messages and large binary tree node structures.

## General Parameters
- **Serialized Message Length:** `22,449,514`
- **Node Count (as Binary Tree):** `102,217`

## Performance Results

| Round | Environment  | Divide and Conquer (DAC) | Dynamic Programming (DP) | Greedy Algorithm |
|-------|-------------|--------------------------|--------------------------|------------------|
| 1     | Kubernetes  | 00:00:00.7320003ms       | 00:00:01.0453663ms       | 00:00:01.3377142ms |
| 2     | Kubernetes  | 00:00:00.6475686ms       | 00:00:00.7762282ms       | 00:00:01.1334474ms |
| 3     | Kubernetes  | 00:00:00.6847728ms       | 00:00:00.7404180ms       | 00:00:01.1533197ms |
| 4     | Docker      | 00:00:01.1069281ms       | 00:00:01.5946838ms       | 00:00:01.6620110ms |
| 5     | Kubernetes  | 00:00:00.9446438ms       | 00:00:00.9533669ms       | 00:00:01.2435652ms |

## Insights & Observations

### **Performance Variations**
- **Divide and Conquer (DAC)** consistently achieves the lowest execution time, making it the most efficient approach in this evaluation.
- **Dynamic Programming (DP)** demonstrates moderate performance, showing slight variation between rounds.
- **Greedy Algorithm** consistently has the highest execution time, indicating it may not be ideal for tasks requiring rapid traversal.

### **Environmental Impact**
- **Kubernetes** environments yield significantly better execution times than **Docker**, suggesting that Kubernetes optimizations favor these algorithms.

### **Round Comparisons**
- **Kubernetes-based rounds** generally favor **Divide and Conquer**, where execution times remain minimal.
- The **Docker round (Round 4)** shows increased execution times across all algorithms, emphasizing possible inefficiencies introduced by the environment.

## **Important Note on DP vs. DAC Performance**
The execution time **difference between DP and DAC can be not so noticeable**, even within similar environments. The **only true advantage DP holds over DAC is its caching mechanism**, which prevents redundant calculations. However, this caching benefit can sometimes be negated depending on the structure of the problem. In many cases, DAC still outperforms DP simply due to its direct computational efficiency, even though DP theoretically offers optimization via memoization.

## Conclusion
This evaluation highlights the importance of choosing the right algorithm for performance-sensitive tasks. **DAC emerges as the best-performing approach in this context**, while **DP provides a stable alternative** with marginal benefits from caching. **Greedy algorithms, though simplistic, prove to be inefficient for solving problems requiring optimal traversal decisions.**

---

