Verilog HDL, FSM & RISC-V Processor Designs

A comprehensive collection of combinational circuits, sequential building blocks, Finite State Machines (FSMs), and pipelined RISC-V processor architectures written in Verilog HDL. Every module includes self-checking testbenches, behavioral simulation waveforms, and post-implementation reports (schematics, power, and resource utilization) generated in Xilinx Vivado targeting the Artix-7 FPGA (xc7a35tcpg236-1).

Repository Directory

1. RISC-V Processor Architectures

RISC-2STAGE/ – 32-bit 2-stage pipelined RISC-V processor (riscv_2stage.v, tb_riscv_2stage.v) supporting ADD, SUB, AND, OR, ADDI, LW, SW, and BEQ with branch flushing, RTL schematics, power/utilization reports, and multi-part waveforms.

RISC-5-STAGES/ – 5-stage pipelined RISC-V processor (riscv_5stage.v, tb_riscv_5stage.v) featuring full pipeline stages, detailed RTL schematics, simulation waveforms, and a complete project report (RISCV_5Stage_Pipeline_Project_Report.docx).

DAY3_AND_4/ – Pipelined RISC-V implementation (Risc_v_pipelined.v, Risc_v_pipelined_tb.v) verified with machine-code hex programs (program1.hex), waveform captures, and combined project documentation (PROJECT_REPORT_RISC_V_DAY3AND4.docx).

DAY4/Data_hazard_handing/ – Pipeline data hazard handling and forwarding logic (act4_1_data_hazard.v, tb_act4_1_data_hazard.v) with RTL schematics and hazard resolution waveforms.

2. Finite State Machines (FSMs)

WASHING-MACHINE/ – Moore FSM controller (washing_machine.v, washing_machine_tb.v) sequencing through IDLE, FILL, WASH, DRAIN, RINSE, SPIN, and DONE states, complete with schematic, power, and utilization reports.

ATM-CONTROLLER/ – Sequential FSM (atm_control.v, tb_atm_control.v) modeling ATM transaction states, control outputs, waveforms, and Vivado implementation reports.

ELEVATOR/ – 3-floor elevator state machine controller (elevator_3_floors.v, tb_elevator_3_floors.v) handling multi-floor requests, schematics, power, and utilization summaries.

3. Day 1: Combinational & Sequential Fundamentals (DAY_1/)

Includes lab notes (Notes_day1.pdf) and seven sub-modules with RTL sources, testbenches, and simulation waveforms:

Barrel_Shifter/ – Multi-bit combinational barrel shifter (Barrel_shifter.v).

Edge_Detect/ – Synchronous rising/falling edge detector (edge_detect.v).

LSTR_Shifter/ – Linear Feedback Shift Register (lfsr.v) and shift register (shiftreg.v).

Parameterized_ALU/ – Configurable-width Arithmetic Logic Unit (parameter_alu.v).

Priority_encoder/ – Priority encoder (encoder.v) and decoder (decoder.v) modules.

Register_File/ – Multi-port synchronous register file (regfile.v).

Ripple_carry_adderandsub/ – Ripple-carry adder/subtractor (ripple_carry_adder_sub.v).

Up_Down_Counter/ – Synchronous bidirectional up/down counter (up_down_counter.v).

4. Day 2: Advanced Sequential & Memory Systems (Day_2/)

Includes lab notes (Notes_Day2.pdf), FSM design review (Design_Review_activity_2.4.pdf), and six sub-modules:

RAM, ROM and Watchdog Timer/ – Integrated memory and watchdog timer design (ram_rom_wdt.v) with schematic and waveform.

Round_Robin_Arbiter/ – Fair round-robin bus arbiter (arbiter.v) with full Vivado implementation reports.

Sequence_Detector/ – Moore FSM binary sequence detector (seq_moore.v) with schematics and utilization reports.

Synchronous_FIFO/ – Parameterized synchronous First-In-First-Out buffer (fifo.v) with full/empty flags and Vivado reports.

Traffic_Light_with_Pedestrian_Request/ – Smart traffic light FSM controller (traffic.v) with pedestrian crossing support and Vivado reports.

Vending_Machine_Controller/ – Coin-operated vending machine FSM (vending.v) with dispense, change, and refund logic plus Vivado reports.

5. Standalone Arithmetic & Register Components

ALU_Components/ – 4-bit Arithmetic Logic Unit (alu4.v, alu4_tb.v) with schematic, power, utilization, and waveform captures.

HALF-ADDER-4BIT/ – 4-bit half adder (half_adder_4bit.v, tb_half_adder_4bit.v) with full Vivado implementation visuals.

FLIP-FLOP/ & FLIP-FLOP-4BIT/ – Synchronous single-bit (d_flip_flops.v) and 4-bit (d_flip_flop_4bit.v) D flip-flop registers with testbenches and reports.

Toolchain & Target Hardware

HDL: Verilog (IEEE 1364)

EDA Toolchain: Xilinx Vivado Design Suite (2026.1)

Target Device: Xilinx Artix-7 (xc7a35tcpg236-1)

Set Top Modules

Click Run Simulation → Run Behavioral Simulation to verify waveforms and inspect Tcl Console PASS/FAIL logs.

Click Run Synthesis and Run Implementation to generate RTL schematics, slice utilization, and power/timing reports.
