# AMBA APB4 Protocol using Verilog

## Overview

A Verilog implementation of the AMBA APB4 (Advanced Peripheral Bus) protocol featuring an APB Master, APB Slave, and integrated cache memory for read/write verification. The project includes functional simulation, protocol verification, and synthesis support.

## Features

- APB4 Master
- APB4 Slave
- Cache Memory
- Read and Write Transactions
- FSM-based Bus Control
- Functional Verification
- Simulation Testbench

## Project Structure

- RTL/ : APB Master, Slave and Wrapper modules
- Simulation/ : Testbench and simulation files
- Architecture/ : Bus architecture diagrams
- Documentation/ : Project documentation

## Protocol Architecture

![APB Architecture](Architecture/APB_Architecture_CR.png)

---

## Verification

The design verifies:

- Write transactions
- Read transactions
- Cache memory functionality
- Slave error handling
- Complete APB communication flow

---

## Simulation

The project supports simulation using:

- QuestaSim
- Vivado

Simulation scripts are included for both environments.

---

## Tools Used

- Verilog HDL
- QuestaSim
- Vivado

---

## Future Improvements

- Support multiple APB slaves
- Performance optimization
- Extended verification coverage
- UVM-based verification environment

---

## Author

Bhuvan Malhotra
