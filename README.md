# UVM-RAL-Based-Verification-of-APB-Register-Block
UVM RAL-Based Verification of APB Register Block
🚀 **Learning Milestone: UVM RAL-Based Verification of APB Register Block**

As part of advancing my **Digital Design Verification skills**, I implemented a **UVM-based verification environment with UVM Register Abstraction Layer (RAL)** for an APB-based register block.

The DUT consists of multiple registers (control + data registers), accessed through an APB-like interface.

This project helped me gain hands-on understanding of how **register models interact with real bus protocols using adapters and predictors** in a UVM environment.

🔹 **Key Implementations**

• APB-based DUT with multiple registers (control + data registers)
• Complete UVM testbench *(Driver, Monitor, Sequencer, Agent, Scoreboard, Environment)*
• Register modeling using `uvm_reg`, `uvm_reg_field`, and `uvm_reg_block`
• Custom `uvm_reg_adapter` for APB transaction mapping
• **Explicit `uvm_reg_predictor`** for accurate register mirroring
• Register read/write sequences for multiple registers
• Scoreboard-based data checking

💡 **Concepts Practiced**

UVM architecture, APB protocol basics, RAL modeling, adapter (`reg2bus` / `bus2reg`), explicit prediction, register mirroring, and transaction-level verification.

This project strengthened my understanding of **how register-level verification is performed in real SoC environments using UVM RAL**.

🔗 **EDA Playground:**
(Add your link here)

💻 **GitHub Repository:**
(Add your repo link here)

#UVM #SystemVerilog #DigitalVerification #VLSI #VerificationEngineer #RTLVerification #APB #LearningJourney
