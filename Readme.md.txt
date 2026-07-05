

Arithmetic Logic Unit (ALU)
An arithmetic logic unit (ALU) is combinational logic circuit which is typically used to implement a CPU's arithmetic and logic operations. An ALU will typically take one or two input operands and output a result along with a set of status bits. A selection input will determine the operation performed.

Arithmetic Operations
The set of arithmetic operations will include at least addition and subtraction. Some more basic designs have only an adder/subtractor circuit for the arithmetic part.

Logic Operations
Logic operations are usually implemented with the standard logic gates such as AND, OR etc. Obviously, the set of logic operations will need to be adequate, i.e. the programmer could use the set to implement any logic operation.

Status Bits
An ALU will typically output status bits indicating overflow, carry/borrow, negative result, and zero result. It is usually the case that all operations can set the zero result status bit, but only arithmetic operations can set the overflow, negative result and carry/borrow bits.

Example
Consider a basic 16-bit ALU which takes two operand inputs A and B, and generates the operation output Y and the status bits C (Carry/borrow), V (oVerflow), N (Negative result), and Z (Zero result). The 3-bit input Op will select the operation. The specification for the ALU is given in the table below. The column labelled "meaning" shows us the operation at the register transfer level in Verilog notation.

Op	Operation	Meaning
000	Add	Y <= A + B
001	Sub	Y <= A - B
010	And	Y <= A & B
011	Or	Y <= A | B
100	Exclusive or Y <= A ^ B
101	Not	Y <= ~A
110	Unused	Y <= 0
111	Unused	Y <= 0
To build this we will need a 16-bit adder/subtractor for the two arithmetic operations. For the logic operations we will need a circuit for each operation (and, or, exclusive or, and not). Each logic operation circuit will comprise 16 gates of the appropriate type. Except for the not case, each gate takes one bit of each the two operands as its inputs and its output is one bit of the result. In the case of not, the gate will only take input from the A operand. The output of these arithmetic and logic circuits will need to be fed into a 16-bit wide 8-to-1 multiplexer. The binary code shown in the table above (Op) will select the output and, as a consequence, the operation performed by the ALU. The status bits C and V can be calculated by the adder/subtractor without much problem. All that remains is some simple logic to select the adder/subtractor's C and V outputs when it is an arithmetic operation, or binary zeroes if it is a logic operation. The Z status output can be the output of a comparator which compares the multiplexer's output with zero. The N status is the most significant bit of the result which is the sign of a two's complement value. This status bit is only set when the operation is an arithmetic operation.