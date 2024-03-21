# Welcome to the RISC-V_Processor wiki!


Design of a RISC V based processor to implement the below operations : 
1. Addition
2. Subtraction
3. Logical operations (OR, AND, XOR etc)
4. Comparision


# RISC V PROCESSOR


![WhatsApp Image 2024-03-21 at 12 10 35 PM](https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/8a182186-254c-4452-aa07-41046bcaa2ac)






















## PROCESSOR.v

It is the top module of RISC 5 processor 
Here  Instantiating the CONTROL ,DATAPATH, IFU module is done
















## IFU.v:(Instruction fetch unit)



<img width="290" alt="Screenshot 2024-03-21 202728" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/99b8a0a2-907a-4bee-9c74-977142cda8d3">


The instruction fetch unit has clock and reset pins as input and 32-bit instruction code as output.
Internally the block has Instruction Memory, Program Counter(P.C) and an adder to increment counter by 4, on every positive clock edge.
                




## ALU.v

<img width="463" alt="Screenshot 2024-03-21 202807" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/5f390cd1-1784-452e-a082-16f4cbc91f68">

ALU module takes two operands of size 32-bits each and a 4-bit ALU_control as input.
Operation is performed on the basis of ALU_control value.
         000 Add(A+B)
         001 Subtract (A-B)
         010 Bitwise-AND
         011 Bitwise-OR
         101 camaparision
         100 Bitwise-XOR


output is 32-bit ALU_result

        
If the ALU_result is zero, a ZERO FLAG is set.







## CONTROL.v


<img width="494" alt="Screenshot 2024-03-21 202858" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/8f8c4510-5bfe-469e-9703-2e8aca722147">



Here we are designing a control module for the processor using Verilog. It takes opcode, funct3, and funct7 inputs and produces ALU control signals and a register write control signal as outputs.
Where 
Alu_control : This output port provides a 3-bit control signal to the ALU 
Regwrite_control : This output port indicates whether the instruction being executed requires writing to a register i.e ‘1’ for write , ’0’ for no write


We are executing whenever any of the input changes and, 
If the opcode is equal to 7’b0110011 then  regwrite_control is set to 1 , indicating that the result of the operation should be written back to register


Depending upon values of funct3 and funct7 function codes, we are setting the alu_control signal to perform different operations like ADD, SUB, OR, AND, XOR, Comp.
















## DATAPATH.v
 Instantiating the register file , ALU module




## Testbench.sv file

This is the testbench code for ALU Processor.

Firstly will initialize the Processor name say here it is "PROCESSOR.v", then inside the module clock, reset are declared as reg and zero as flag variable declared as wire.

Instantiating the processor where all the input, output, reg, wire are specified.

Next the simulation data are dumped,reset is set for 1 initially , later to 0.

 Clock is initialized to zero, then generation of clock where for every 20 time units clock is inverted.

Then  termination of the simulation takes place, so, after 300 time units have passed, the simulation will end.

 

### github code link:

https://github.com/sumanthbs17/RISC-V_Processor



















