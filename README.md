# 8-bit Multiplier using Shift-and-Add Algorithm (Verilog)

## 📌 Overview
This project implements an **8-bit unsigned binary multiplier** using the **shift-and-add algorithm** in **Verilog HDL**. The design is simulated and verified using **Xilinx Vivado**.

Instead of relying on the built-in `*` operator, the multiplier is constructed using basic arithmetic and control logic to clearly demonstrate how binary multiplication works at the hardware level.

---

## ⚙️ Algorithm Used: Shift-and-Add
Binary multiplication is performed using the following steps:

1. Initialize the product to zero.
2. Check the LSB of the multiplier.
3. If the LSB is `1`, add the multiplicand to the partial product.
4. Left-shift the multiplicand.
5. Right-shift the multiplier.
6. Repeat for 8 clock cycles.

This approach closely mirrors how multiplication is implemented in hardware datapaths.

---

## 🧠 Design Details
- **Multiplier Width**: 8-bit  
- **Multiplicand Width**: 8-bit  
- **Product Width**: 16-bit  
- **Architecture**: Sequential (Shift-and-Add)
- **Clock Driven**: Yes  
- **Reset Support**: Yes 

---

