# SWYNEX-Specify-logic
Swynex VLSI Internship – Task 01

1. Project Overview

This project implements and validates a simple digital controller using Boolean logic. The controller produces an output based on four binary input signals.

2. Objective

To design, understand, analyse and verify a digital controller using Python and digital logic concepts.

3. Inputs and Output

Inputs:

- Reset
- Enable
- Input A
- Input B

Output:

- Y

All inputs and outputs are binary values (0 or 1).

4. Logic Specification

Boolean Expression:

Y = NOT(reset) AND enable AND input_a AND input_b

The output Y becomes 1 only when:

- Reset = 0
- Enable = 1
- Input A = 1
- Input B = 1

For all other combinations, the output is 0.

5. Tools Used

- Visual Studio Code
- Python
- Python CSV Module
- CircuitVerse
- Microsoft Excel

6. Verification and Validation

- All 16 possible input combinations were checked using Python.
- The calculated outputs matched the expected outputs.
- Additional validation tests were performed for:
  - Normal input
  - Missing input
  - Invalid input

7. Results

- Total input combinations: 16
- Output 1: 1 combination
- Output 0: 15 combinations
- Data analysis result: All cases matched
- Additional validation tests: 3 passed

8. Design Assumptions

- Reset is assumed to be active-high.
- The controller uses combinational logic.
- No clock or stored state is specified in the given dataset.

9. Limitations

- This is a simulation-based project.
- Physical hardware implementation was not performed.
- Timing, power consumption and propagation delay were not evaluated.

10. Conclusion

The digital controller was successfully analysed and validated using the given dataset. The calculated outputs matched the expected outputs according to the Boolean logic. The project helped in understanding basic digital circuits, Boolean expressions and input validation.