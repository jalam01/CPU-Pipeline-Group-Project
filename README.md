1.1 Overview 

Our single-cycle CPU program’s main loop has two main structural elements: 

5-stage execution in order (IF, ID, EXE, MEM, then WB). 

Ternary statements representing multiplexors for stage inputs. 

 

The implementation is in C++ version 17 (C++17). Our programming paradigm for this project is a blend of object-oriented programming and procedural programming. 

 

We use header files extensively for organization of the code base and separation of concerns. 

They are considered to be in two separate categories: utility and CPU objects.  
 

“Utility” headers include the following: 

Init.hpp: Used to process the input arguments and populates the instruction memory. 

Printing.hpp: Contains logic for printing the output of the program. 

Exit_codes.h: Simple integer declarations for use in applicable functions. 

 

“CPU Object” headers include: 

Instruction.hpp: Declares and defines an “Instruction” object. This object is designed to hold information about the instruction’s fields and values. As later discussed, this object is used to represent how that information travels through the single-cycle CPU. 
 

Control_Unit.hpp: Contains logic for managing global and ALU control signals. 

Fetch.hpp: Contains fetch() logic. 

Decoder.hpp: Contains decode() logic. 

Execute.hpp: Contains execute() logic, including ALU logic. After extension for jal and jalr instructions, this function also includes program counter addition logic. 
 

Data_Memory.hpp: Contains mem() logic. 

Writeback.hpp: Contains writeback() logic. 

 

Note that as shown in the GitHub repository (the latest commits), the single-cycle CPU portion of the program already contains the modified logic for jal and jalr instructions. 

 
1.2 Code Structure 

1.2.1 The Main While-Loop 

The single-cycle CPU while loop runs as long as the current PC value points to a valid instruction in the instruction memory. During this time, the functions fetch(), decode(), execute(), mem(), and writeback() are executed sequentially.  
 

Between the execution of decode() and execute(), aluControl() is called to generate the ALU control signal for execute(). The register rs1 from the fetched Instruction is always used as the first operand of the ALU. Either the Instruction’s rs2 or its immediate value is used for the second operand depending on the control signal ALUSrc. These variables are used by execute() immediately after. 

 

After execute() is performed, a data value is retrieved from memory via mem(). If the memWr control signal is on, then the return value is actually a generic success code. The program logic maintains the invariant that memory data is only ever used for writeback() when memWr is off. 

 

After writeback() is performed, the total_clock_cycles variable is incremented and used for output printing.  


1.2.2 FETCH 

Fetch() takes the parameters: 

PC 

instructionMemory 

aluZero 

branch 

branch_target 

printQueue 
 

It first computes PC/4 and checks if it is still within the bounds of I-Memory. It stores a local copy called “nextPC” that is PC is incremented by 4 and fetches the (PC/4)-th instruction. 

The function then checks if both branch and alu_zero are true. If so, fetch() will set the global PC to branch_target, otherwise to nextPC. The change is saved to be printed later. 

1.2.3 DECODE 

Decode() takes parameters: 

instruction 

ctrlSignals 

registerFile[32] 

 

The bulk of decode() logic is in decoding machine code. Decode() first extracts the lowest seven bits of the instruction to determine the opcode, then dispatches decoding based on the format the opcode belongs to. The function creates a default Instruction object and populates its fields accordingly, with explicit function calls to read the fields as signed values and/or sign-extended values when appropriate. The instruction object also holds the value of its source registers in addition to their indices. 

 

The English name of the operation retrieved from hash maps. This feature was grandfathered in from HW3 and is only ever used for debugging purposes. 
 
This function also calls controlUnit() to generate the control signals. See Section 1.2.7. 

 

1.2.4 EXECUTE 

Purpose of the header: 

The purpose of this header is to simulate the Execute stage of a processor datapath. The execute stage performs arithmetic and logical operations using the ALU and determines the next program counter value for branches and jump instructions. 

 

Contains the following three functions: 

-ALU() 

-programcounterCounterAdder() 

-execute() 

 

The functions work together to process operands, generates the ALU results, and it determines branch/jump targets, and updates control signals. 

 

How each function works: 

ALU(): This function performs the arithmetic and logical operations based on the ALU control signal. It will update ‘’alu_zero’’ flag when the result equals zero. 

Parameters: 

Variable name 

Description 

alu_intake_1 

First operand 

alu_intake_2 

Second operand 

alu_control 

ALU operation selector 

alu_zero 

Reference variable used to store the zero flag 

 

The function utilizes switch case statement to determine which operation to execute. Each case corresponds to a specific ALU control code. 

Example: 

Case 0b0010: 

   alu_result = alu_intake_1 + alu_intake_2; 

   break; 

We can see this performs addition. 

When the operation completes, the function checks whether the result is zero: 

alu_zero = (alu_result == 0) 

If true, the zero flag will be 1, otherwise it becomes 0. Then the ALU results are returned. 

 

programCounterAdder(): The purpose of this function is to determines the next instruction address based on branch and jump conditions. 

Parameters: 

Variable name 

Description 

sign_extended_offset 

Immediate offset from instruction decoding 

currPC 

Current program counter 

pc_plus_4 

Incremented PC value 

alu_zero 

Zero flag 

branch 

Branch control signal 

jump 

Jump control signal 

PCSrc 

Indicates jalr behavior 

operand1 

Register value used for jalr 

 

Now let’s discuss the branch and jump logic.  

Branch: A branch occurs only when “branch == true” and “alu_zero == true”.  

 

pc_plus_4 + (sign_extended_offset << 1) 

 

The offset is shifted left by one to account for instruction alignment. 

 

Jalr: When the else statement sees that it is a jalr it will use the relative parameters -> “operant1 + sign_extension_offset”. This will use the register value and the immediate offset. 

 

Jal: When the else statement sees that it is a jal it will  jump and use “currPC + (sign_extended_offset << 1)”. 

 

If there is no branch or jump it will just “return pc_plus_4;” 

 

Execute(): This function combines ALU execution and branch target generation into a single stage. 

Parameters: 

ALU operands  

ALU control signal  

Branch/jump control signals  

Program counter information  

Register source values 

First it will call ALU with “int alu_result = ALU(...);”, this will compute the arithmetic or logical result and updates the zero flag. Next, the branch target address is generated “branch_target = programCounterAdder(...);”, and then finally the alu result is returned. 

Since the subtraction result is zero, the branch condition becomes true and the PC is updated to the branch target. 

Conclusion: This header simulates the Execute stage. ALU handles arithmetic and logical operations; the program counter logic determines flow for branches and jumps. 


1.2.5 MEM 

Purpose of the function: 

The mem() function is responsible for deciding whether to write into memory or retrieve from memory. It takes parameters: 

dataMemory[32] 

address 

value 

memWrite 

printQueue 

 

“address” represents the index of the data memory being accessed, after being divided by 4. If the memWrite control signal is on, mem() will set dataMemory[address/4] to value, save that change to be printed later, and return a “success” value. Otherwise, the value stored at that index (address/4) will be returned for use in writeback(). 

 

1.2.6 WRITEBACK 

Purpose of the header: 

The writeback() function simulates the Writeback stage of the processor pipeline. Its purpose is to store the result of an instruction into the register file. 

Depending on the control signals, the value written back may come from: 

- the ALU result, or  

-data retrieved from memory.  

The function also ensures that register x0 always remains zero, which follows the RISC-V architecture specification. 

Parameters: 

alu_result 

Result produced by the Execute stage 

mem_read_data 

Data retrieved from memory 

reg_write 

Enables writing to the register file 

mem_to_reg 

Selects memory data or ALU result 

register_file[32] 

Array representing CPU registers 

destination_register 

Register index to write into 

printQueue 

Queue used for logging register modifications 

 

Writeback():  The function begins by checking whether the reg_write control signal is enabled. If rewrite is false, the function does not modify the register file and exits immediately. 

 

If writing is enabled, the function determines which valu should be stored in the destination register. This decision is controlled by the mem_to_reg signal. 

 

If  mem_to_reg is true, the function writes mem_read_data into the register file. This is for load instructions that retrieve data from the memory. 

 

If mem_to_reg is false then it is going to write to the alu_result into the register file. This is commonly used for arithmetic and logical instructions. 

 

The selected value is stored in register_file[destination_register]. 

After the write operation, the function resets register x0 to zero using storeMemory(register_file, x0, 0). This guarantees that the zero register always maintains the constant value required by the RISC-V architecture. 

Finally, if the modified register is not x0, the function records the register update in printQueue using addPrintEvent(). This allows register modifications to be displayed later for debugging and simulation output purposes. 
 

1.2.7 CONTROL UNIT 

The controlUnit() function acts as an entry point to the ControlUnit class, which itself is an interface to the global control signals. ControlUnit stores pointers to the global control signals and provides getters and setters for them. controlUnit() updates the control signals via the setters based on the opcode passed into it by decode(). 

1.2.8 ALU CONTROL 

aluControl() takes parameters: 

ALUOP from the global control signal 

Funct3 field from Instruction 

Funct7 field from Instruction 

It provides the ALU Control signal to be used in execute() based on these three fields. 

2.1 Overview 

The four portions of the code that changed to include jal and jalr instructions were: 

Control_Unit.hpp 

Fetch() 

Execute() 

Main.cpp (main while loop, just after execute() is executed, and global variables) 

 

Three new global control signals were added: 

Jump 

PCSrc 

ALUSrc2 

 

These control signals are used to decide whether the PC value should be set to the branch_target, whether the branch_target base is calculated from an immediate or register value, and whether the ALU takes a copy of the PC value as an operand, respectively. 

 

In addition, a new ALUOP and ALUCtrl value was defined: 3. ALUOP is set to 0b011, and the corresponding ALUCtrl is 0b0011, both corresponding to jump instructions. 
 
nextPC was added as a global variable, as well as the currPC, which is to be interpreted as a copy of the PC before incrementation. This value is sent to the ALU in the case of jump instructions for calculating PC offsets. 

 

2.2 Baseline Code Structure 

PC logic was removed from fetch(). It was then added just after execute() in the main while-loop, though it is still considered as part of the EXECUTE stage. 

 

Operand1 of the ALU is no longer unconditionally the value stored in rs1. If the ALUSrc2 signal is on, then operand1 will be the PC+4 value, and otherwise as usual from rs1. 

 

Execute() now includes programCounterAdder(), which contains the logic for calculating the branch target.  

 
 
 
 
 
 
 

2.2.1 MODIFIED FETCH 

Fetch()’s parameter list was modified to: 

PC 

nextPC 

currPC 

instructionMemory 

printQueue 
 

fetch() sets currPC to PC, and nextPC to PC+4, in addition to returning the (PC/4)-th instruction. It is no longer responsible for setting PC.  

 

2.2.2 MODIFIED CONTROL UNIT 

The new control signals, jump, PCSrc, and ALUSrc2 have been incorporated into the ControlUnit class. ControlUnit() updates these signals accordingly.  

 

2.2.3 MODIFIED EXECUTE AND PROGRAMCOUNTERADDER 

Execute()’s parameters now include: 

currPC 

jump 

PCSrc 

Rs1 

 

Execute() computes the ALU output as usual, but now outputs operand1 (PC+4) when  

alu_ctrl = 0bb0011 

 

ProgramCounterAdder()’s parameters include: 

signExtendedImmediate 

currPC 

pc_plus_4 

alu_zero 

branch 

jump 

PCSrc 

Operand1 

This function outputs PC + left-shift-1-imm if (jump AND !PCSrc) for jal, rs1 + imm if (jump AND PCSrc) for jalr, and PC+4 + left-shift-1-imm if (branch AND alu_zero) for beq. 
 
The global branch target is no longer within Execute.hpp. It follows just after the function call in main.cpp. 
 
 

2.4 Execution Results 
To run sample 1, enter the terminal command “./[executable name] [program file name] –sample-2” or use the provided MakeFile command “make sample2” having the program file in the directory ~sample/*. Both are shown above. 
To run sample 1, enter the terminal command “./[executable name] [program file name] --sample-1” or use the provided MakeFile command “make sample1” having the program file in the directory ~sample/*. Both are shown above. 

2.5 Challenges and Limitations 

One challenge our team encountered with extending the RISC-V CPU program was implementing all required paths for data such as PC for both jal and jalr, and for the value from rs1 for jalr, while maintaining distinct paths for the two instructions. We were initially under the impression that PC logic must still be restricted to fetch(), though as we developed the software we realized the PC logic being in execute was natural. 

 

3. Pipelined RISC-V CPU  

3.1 Overview 

In our pipelined CPU portion of the program, the functions we created for the main parts of the project were logically unchanged. The main while-loop for the pipelined CPU, however, was significantly restructured. 

 

The stages now execute in reverse order, like in the timing diagrams as seen from the top-down for each clock cycle. This is so that the latter stages operate on the instruction fetched in the previous cycle. If they were ordered as in our single cycle CPU, then each instruction would flow through all five stages in one iteration in each clock cycle. 

 

Pipeline registers (pipeline_registers.hpp) have been added in the form of classes, each with encapsulated data necessary for both themselves and for the following pipeline registers. In addition to storing relevant control signals and stage outputs, these registers store a “valid bit,” which is used to determine whether the stage contains meaningful values, such as that of a previously fetched instruction. 

 

A HazardDetectionUnit class is added for detecting when to stall, having implementations of both load-use hazard detection and read-after-write hazard detections. Stalls are implemented by forcing a NOP() function call onto the ID/EXE pipeline register once the current clock cycle’s EXE stage is complete and ID starts. Each stage checks the preceding stage’s valid bit. If it is empty, the stage will carry that empty bit forward through the pipeline unless actual work is done during that stage. 

 

The termination condition for the while-loop now is not only when PC/4 points to an out-of-bounds instruction-memory address, but also when there are no pipeline registers in the CPU that contain instructions (i.e., all valid bits are false). 

 

3.2 Baseline Code Structure 

The pipelinedCPU() function instantiates each buffer register object as well as a PipelineObject class. This class is defined in pipeline_registers.hpp and is used only to check for an empty pipeline for the while-loop termination condition. 

 

The main while-loop contains all five stages as seen in singleCycleCPU(). However, the logic surrounding each stage and their execution order differs. The stages are performed in reverse order. 

 

WRITEBACK writes either the memory data or the ALU result to the register file if regWrite is true, but if the MEM_WB buffer it uses as input is marked as “valid.” If it is invalid, then this function is not called (i.e., WRITEBACK does nothing). 

 

MEM accesses the data memory for both loads and stores as before. The function mem() is only called if the incoming buffer EXE_MEM is marked as valid, and if so, populates MEM_WB with its output values and marks the following buffer MEM_WB as valid. Other information from EXE_MEM is populated into MEM_WB as well. Otherwise, MEM stage is not performed and then marks the MEM_WB buffer as invalid. 

 

EXECUTE performs both ALU operations and branch target computation. It also determines which value PC should be updated to and updates the EXE_MEM buffer, all as long as the ID_EXE buffer is marked as valid. Otherwise, EXECUTE logic is not performed and EXE_MEM is marked as invalid. 

 

In the case of branch or jump taken, EXECUTE calls NOP() for the IF_ID buffer, effectively flushing the incorrectly fetched instructions following the controlling instruction. 

 

DECODE decodes instructions as usual, using information from the IF_ID buffer, however it has two conditions. First, the boolean value stall must be false, and second, the IF_ID buffer must be marked as valid, the latter of which indicates it is decoding a fetched instruction. The boolean value of stall is determined every clock cycle by the HazardDetectionUnit. DECODE also manages the operand inputs using both ALUSrc and ALUSrc2 signals. Its outputs are stored in the ID_EXE buffer and marks the ID_EXE buffer as valid. If both stall is true or IF_ID is marked invalid, the stage marks ID_EXE as invalid. 

 

FETCH as a stage in pipelinedCPU() now increments the PC value by 4 to fetch the next instruction each cycle. As long as there is no stall in the pipeline AND the PC value points to a valid instruction in I-Memory, it will fetch the next instruction and increment PC by 4. If there is simply no stall and PC is out of bounds, it will mark the IF_ID buffer as invalid because it has not fetched a new instruction, and therefore PC is no longer incremented. 

 

3.2.1 HAZARD DETECTION UNIT; load_check_hazard() and RAW_hazard() 

The HazardDetectionUnit class is defined in hazard_detection.hpp and stores pointers to the pipeline registers to reference each cycle. It supports detection of load-use hazards and read-after-write hazards. 
 

Load_check_hazard() checks whether the destination register in ID_EXE is the same as either of the source registers in IF_ID. If so, it returns true, and otherwise false. This function also returns false when the ID_EXE buffer is marked as invalid or when the memRd signal is off. 

 

RAW_hazard() checks both the EXE and MEM stages for hazards.  
If ID_EXE holds valid information, its destination register is compared with the source registers held in IF_ID. If either are the same, the destination register is not the zero register, and the regWrite signal in ID_EXE is on, then a stall is inserted. 

If EXE_MEM holds valid information, the same check is applied to the destination register stored in EXE_MEM and the source registers in IF_ID. 

 

stallPipeline() runs both functions, and is the one called in main.cpp to handle stalling. 

 

3.2.2 PipelineObject; pipelineDrained() 

The PipelineObject is a convenience wrapper of all the pipeline registers to check for the termination condition. It stores pointers to every instantiated pipeline register object, the global PC, and a copy of the I-Memory’s size. 

 

pipelineDrained() checks for both out-of-bounds PC value and all pipeline registers being marked invalid. If both conditions are true, then the function returns true, indicating that program execution is finished. 

 

3.2.3 The Pipeline Registers; Information and NOPs. 

Every pipeline register holds the relevant information from the preceding stage as well as all information needed for future stages. 

 

In the case of IF_ID, it stores the PC and nextPC values, the instruction in machine code, and the source registers. Because of this, bitfield extraction logic was moved from decode.hpp() to a separate bit_utils.hpp, so that the declaration may be used for both headers.  

 

The ID_EXE stage holds the greatest amount of information, because it stores every control signal in addition to other information. 

 

Every pipeline register class contains getters for every piece of data. However, their individual setters are private. The pipeline registers are designed to have their information updated all at once, rather than individual pieces, so that all information may represent the results of the previous stage. 
 
Only the IF_ID and ID_EXE pipeline registers include a NOP() function. Both’s NOPs set every value to zero and marks the object as invalid, effectively flushing those pipeline registers. These empty-valued stages are carried through the pipeline in the main while-loop. 

 
3.4 Execution Results 

To run sample 1, enter the terminal command “./[executable name] [program file name] –sample-1 --pipelined” or use the provided MakeFile command “make sample1_pl”. Both are shown above. 

3.5 Challenges and Limitations 

The main challenge we faced in implementing a five-stage pipelined CPU into our program was figuring out how to represent instruction-level parallelism in a procedural language. We redesigned the pipelinedCPU() while-loop multiple times to not only simulate this parallelism, but also to support stalling logic. 


Our team also faced time limitations for this implementation. As we developed the code, we struggled with maintaining its organization while implementing various portions all together. Keeping track of all these logical parts at once became somewhat unmanageable for us to continue authoring. While this was expected to happen due to the inherent nature of the five-stage pipeline logic, wiring our pre-existing logic into the pipelined CPU challenged how we thought about the logic, and pushed us towards a viable solution. 

 
 
