# 8-Bit-Odd-or-Even-Using-8085

## Aim:
To write an 8085 microprocessor program to check whether a given 8-bit number is odd or even.

## Apparatus Required:
•	Laptop with an internet connection

## Algorithm:
1.	Load the number from a specified memory location into register A.
2.	Perform an AND operation with 01H to check the least significant bit (LSB).
3.	If the result is 0, the number is even; otherwise, it is odd.
4.	Store the result in a specific memory location (odd or even flag).


## Program:
```
LDA 4200H
ANI 01H
JZ L1
MVI A, 01H
JMP L2
L1:MVI A, 02H
L2:STA 4300H
HLT
```
## Verification ODD:
<img width="1035" height="1600" alt="image" src="https://github.com/user-attachments/assets/1507fb68-9594-431b-8edd-fd218005e565" />
<img width="1241" height="1465" alt="image" src="https://github.com/user-attachments/assets/f36bbd01-2454-4fde-a380-64f40b9a8a75" />



## Input ODD:
<img width="1900" height="817" alt="Screenshot 2026-02-03 102900" src="https://github.com/user-attachments/assets/da4433bd-47b0-4db0-94e2-39ccd3532629" />

## Output ODD:
<img width="1894" height="807" alt="Screenshot 2026-02-03 102919" src="https://github.com/user-attachments/assets/1aaa8dd9-d6fb-42dd-859d-666005e082a8" />

## Verification EVEN:
<img width="968" height="1600" alt="image" src="https://github.com/user-attachments/assets/8a7b184c-8dc9-4212-85fb-fa8f38774bb1" />
<img width="1515" height="1600" alt="image" src="https://github.com/user-attachments/assets/e5545159-52a0-4095-a62c-489fa67c2d1b" />



## Input EVEN:
<img width="1902" height="831" alt="Screenshot 2026-02-03 103222" src="https://github.com/user-attachments/assets/56fabb2a-69e2-4d9d-bfe3-e26177ecd0a8" />

## Output EVEN:
<img width="1898" height="826" alt="Screenshot 2026-02-03 103244" src="https://github.com/user-attachments/assets/b60869b5-9040-457f-b862-fbe295f3d331" />

## Result:
The 8085 microprocessor successfully checks whether a given number is odd or even and stores the result in memory.

