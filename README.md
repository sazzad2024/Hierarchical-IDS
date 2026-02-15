# Hierarchical-IDS: Multi-Stage Threat Detection 🛡️

### **The Project Mission**
In modern cybersecurity, Intrusion Detection Systems (IDS) often fail when facing **Data Drift** or **Minority-Class Attacks** (like 'Analysis' or 'Worms'). This project implements a **Hierarchical Sieve** architecture designed to maximize threat detection without disrupting legitimate business traffic.

---

### **Key Technical Breakthroughs**
*   **The Hierarchical Sieve Architecture**: A two-stage pipeline separating "Business Continuity" from "Forensic Lab" analysis.
*   **Stage-1 Gatekeeper**: A high-precision binary filter achieving **92% Accuracy**/ **91% Normal Traffic Recall**, ensuring 9/10 legitimate users pass uninterrupted.
*   **Stage-2 Forensic Lab**: A specialized multiclass model utilizing **7x Aggressive Weighted Learning** to detect rare threats. 
*   **Adversarial Weighting**: Increased detection of 'Analysis' attacks by **400%** through targeted cost-sensitive learning.
*   **Adversarial Drift Audit**: Integrated drift detection to prune unstable features and maintain long-term signal integrity.

---

### **Performance Results (Tournament Final)**
| Architecture | Accuracy (Overall) | Normal Traffic Recall | Analysis Recall |
| :--- | :--- | :--- | :--- |
| Standalone Baseline | 72% | 68% | 0.22 |
| **Hierarchical Sieve (WINNER)** | **79%** | **91% (Elite)** | **0.69 (4x improvement)** |
| Hybrid Ensemble | 75% | 75% | 0.16 |

---

### **Repository Structure**
*   `CougarShield_Professional_AI_Results.ipynb`: The primary research notebook featuring all modeling logic, confusion matrices, and analysis.
*   `models/`: A directory containing optimized weights for all three architectures (Sieve, Baseline, Hybrid).
*   `README.md`: Project documentation and performance summary.

### **Execution Instructions**
1.  **Clone the Repository**: `git clone <repo-url>`
2.  **Dataset Acquisition**: Download the **UNSW-NB15** dataset from Kaggle or the official repository and place the CSVs in the root directory.
3.  **Run Analytical Notebook**: Open and execute `CougarShield_Professional_AI_Results.ipynb` in your preferred environment (Google Colab recommended).

---
**Technical Portfolio Project**  
*Master of Machine Learning: Cybersecurity Specialization*
