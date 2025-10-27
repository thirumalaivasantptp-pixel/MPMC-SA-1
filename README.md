SKILL ASSIGNMENT-1
----
Write an assembly language program in 8051 to search for a given number in an array of N elements and display whether the number is found or not found.
----
## AIM
write and simulate an 8051 Assembly Language Program using Keil µVision to search for a given number in an array of N elements and display the result (found or not found) using internal registers or memory locations.
 ## Apparatus / Software Required:
1.8051 Microcontroller Kit or Simulator (e.g., Keil µVision / Proteus)
 ## Algorithm:

1.Start the program.

2.Initialize the array of N elements in internal memory.

3.Load the number to be searched into a register (e.g., R7).

4.Initialize a pointer register (R0) to point to the start of the array.

5.Load the total number of elements (N) into a counter register (e.g., R6).

6.Compare each array element with the search number:

.Load the current element into the accumulator using MOV A, @R0.

.Compare it with the search number using CJNE A, R7, NEXT.

7.If both are equal, set a flag register (e.g., R5 = 01H) and jump to the end of the program.

8.If not equal, increment R0 to point to the next element and decrement R6.

9.Repeat the comparison until all N elements are checked or a match is found.

10.If the search completes without finding a match, set R5 = 00H (indicating “not found”).

11.Stop the program (infinite loop).

12.Observe R5 in the Keil register window:

If R5 = 01H → Number Found

If R5 = 00H → Number Not Found
## program
```asm
ORG 0000H

ARRAY_ADDR     EQU 30H      
ARRAY_SIZE     EQU 08H       
NUMBER_TO_FIND EQU 07H   
RESULT_ADDR    EQU 40H     

MAIN:
    MOV R0, #ARRAY_ADDR     
    MOV R1, #ARRAY_SIZE      

SEARCH_LOOP:
    MOV A, @R0               
    CJNE A, #NUMBER_TO_FIND, NEXT  

    MOV A, #0FFH             
    MOV 40H, A            
    SJMP DONE                
NEXT:
    INC R0                  
    DJNZ R1, SEARCH_LOOP     


    MOV A, #00H              
    MOV 40H, A

DONE:
    SJMP $

END
```

## OUTPUT

<img width="1920" height="1140" alt="Screenshot 2025-10-27 084406" src="https://github.com/user-attachments/assets/f43d0b7c-39d8-4d87-879a-c9dd162ee9cc" />

## RESULT

Thus, an 8051 Assembly Language Program was successfully written and simulated using Keil µVision to search for a given number in an array of N elements.
