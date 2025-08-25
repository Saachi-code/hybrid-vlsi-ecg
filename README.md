# Hybrid VLSI Architecture for Real-Time ECG Classification  
**ECE 298 Final Project – Fall 2024**

**Report:** [ECE298_Final_Report.pdf](./ECE298_Final_Report.pdf)  
**Author:** Saachi Jaiswal  
**Advisor:** Dr. Nan Wang, Ph.D.  
**Department:** Electrical & Computer Engineering, California State University, Fresno  

---

## 📖 Overview
This project presents a **hybrid VLSI architecture** for real-time **ECG classification**, combining:
- **Traditional signal processing**: Modified Pan-Tompkins algorithm in Verilog (filtering, QRS detection, RR interval).  
- **Machine learning**: Convolutional Neural Network (CNN) trained on the PTB Diagnostic ECG Database, converted into fixed-point weights/biases for Verilog integration.  

The hybrid approach balances **efficiency** and **accuracy**, achieving:  
- **ML-enhanced CNN**: 11,040/14,000 correct classifications (~79%)  
- **Traditional Pan-Tompkins**: 9,811/14,000 correct classifications (~70%) [oai_citation:1‡FINAL+PROJECT.pdf](file-service://file-WAQbTc21qo8kdSQCtJGCRc)  

---

## 📂 Repository
- `ECE298_Final_Report.pdf` → Complete report (methodology, math, design, synthesis, code, results, figures).  

---

## 🛠️ Tools & Methods
- **Python**: Data preprocessing, conversion to 16-bit fixed-point, weight/bias export.  
- **Verilog (ModelSim)**: Traditional ECG modules + CNN-based ML modules.  
- **Synopsys DC & Design Vision**: Synthesis, netlist, area/power analysis, schematic visualization.  
- **Cadence**: Final synthesis reports and optimization [oai_citation:2‡FINAL+PROJECT.pdf](file-service://file-WAQbTc21qo8kdSQCtJGCRc).  

---

## 🔑 Contributions
1. Implemented **Modified Pan-Tompkins Algorithm (MPT)** in Verilog as a baseline.  
2. Trained and optimized a **CNN model** (TensorFlow/Keras) with dropout, batch normalization, ROC, and confusion matrix analysis.  
3. Converted ML weights/biases into **fixed-point hex files** for Verilog integration.  
4. Integrated **hybrid ML + VLSI system** and evaluated area, power, and timing.  
5. Demonstrated **superior accuracy** of ML-enhanced hardware vs traditional only.  

---

## 📚 Citation
> Jaiswal, S. *Hybrid VLSI Architecture for Real-Time ECG Classification: Integrating Machine Learning with Traditional Signal Processing*. ECE 298 Final Report, Fall 2024.  
