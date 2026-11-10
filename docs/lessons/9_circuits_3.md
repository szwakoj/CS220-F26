# Circuits 3: Subtraction and Flags

Knowing that the ALU is more of a structural idea rather than a definite circuit diagram that must be memorized allows us to now go into circuits that will expand the capabilities of the ALU. This lesson will go through subtraction, comparison, and bit shifting circuits that could be used as operations in a larger ALU. 

For this lesson we will be using a 1-bit ALU slice to construct a full ALU with additional functionality. For this purpose we will assume that the 1-bit ALU slice will represent a circuit with the following design:

![](../img/alu_slice_base.png)


| Op  | Out         |
| --- | ----------- |
| 0   | A AND B     |
| 1   | A + B + Cin |

Note that the following ideas apply to any ALU with any number of operations encoded within, so long as one of the operations is an adder with carry support. 
## Adder/Subtractor Circuit

If we assume that the numbers within the computer will be signed using 2's Complement (See Signed Number Lesson), we can change the ripple carry adder/ALU design to allow for us to do both adding and subtracting using the same circuit by utilizing signed number properties.

When subtracting two numbers, $S = A - B$,  we can reframe the expression into addition: $S = A + (-B)$ . Showing that subtraction is addition with the subtrahend (amount being subtracted) being negated. 

In 2's Complement, in order to negate a number we follow $-B = NOT(B) +1$. If we combine this with the previous fact, we can convert the expression:

-  $S = A - B$
-  $S = A + (-B)$
- $S = A + NOT(B) + 1$

This becomes trivial to implement now since we have an adder circuit and the NOT gate. The $+ 1$ is not a problem either as the full adder circuit contains a C_in on the first adder, allowing us to add 1 from the start. 

To implement it using our previous full adder circuit, we need a method of simply choosing between $B$ and $NOT(B)$ based on if we want normal addition or subtraction. We will call this signal INVB to indicate INVerting the B input before going into the ALU. We need to find the circuit/gate that allows us to get our intended functionality. Since we want selection between two outcomes, one may think of using a MUX with the following functionality:

| INVB | Out    |
| ---- | ------ |
| 0    | B      |
| 1    | NOT(B) |

![](../img/mux_inverter.png)

This does work and some systems use a variation of this, however if we expand the truth table for our intended behavior fully out, there is a one gate solution here.

| INVB | B   | Out |        |
| ---- | --- | --- | ------ |
| 0    | 0   | 0   | B      |
| 0    | 1   | 1   | B      |
| 1    | 0   | 1   | NOT(B) |
| 1    | 1   | 0   | NOT(B) |

If you look at the outputs we can get our intended behavior from a single XOR gate. This means we can feed the B signal through an XOR with an INVB signal that will come from the CU when it needs to invert B for subtraction:


![](../img/ALU_w_inverter.png)

Then like how we chain adders and other slices we can chain their outputs for larger system word lengths:

![](../img/ALU_w_inverter_chain.png)

With this ALU structure, when the CU encounters a SUB instruction, it will do three things:

1. Send the INVB signal in order to invert B to prepare for subtraction via addition
2. Send the ADD signal on OP so that the ALU will output the result of A + (-B)
3. Make the first Cin set to 1 in order to add one: $S = A + NOT(B) + 1$

We have effectively added a new instruction to the CPU without adding an additional operation within the ALU. This now gives an instruction table that the CU will be able to execute:

| Instruction | Op  | Cin | INVB |
| ----------- | --- | --- | ---- |
| AND         | 0   | 0   | 0    |
| ADD         | 1   | 0   | 0    |
| SUB         | 1   | 1   | 1    |

We can continue to add new operations to the ALU block without adding operations directing into each slice. In the next section we will add more flags and signals to allow for comparisons between A and B to be achieved. 

## Comparison Bits

In order to do comparisons at the circuit level, we take advantage of the newly designed subtraction capabilities from the last section and add various status flags to our ALU setup.

To understand how comparison will be achieved via subtraction (and therefore via addition ultimately) lets look at some cases of addition inside of 2's complement binary.

**Case 1: A = B (A = 5, B = 5)**

Step 1: Negate B

```
B        =  5  =  0101
Invert   =        1010
Add 1    =      + 0001
-B       = -5  =  1011
```

Step 2: Add A + (-B)

```
      0101   (A = 5)
    + 1011   (-B = -5)
    ------
    1 0000
    ^
  carry out (discarded)
```

**Result:** `0000` = 0

- Result is all zeros :  **A = B**
- Carry out = 1



**Case 2: A > B (A = 6, B = 2)**

Step 1: Negate B

```
B        =  2  =  0010
Invert   =        1101
Add 1    =      + 0001
-B       = -2  =  1110
```

Step 2: Add A + (−B)

```
      0110   (A = 6)
    + 1110   (-B = -2)
    ------
    1 0100
    ^
  carry out (discarded)
```

**Result:** `0100` = +4

- Sign bit is 0, result is positive : **A > B**
- Carry out = 1


**Case 3: A < B (A = 2, B = 6)**

Step 1: Negate B

```
B        =  6  =  0110
Invert   =        1001
Add 1    =      + 0001
-B       = -6  =  1010
```

Step 2: Add A + (−B)

```
      0010   (A = 2)
    + 1010   (-B = -6)
    ------
    0 1100
    ^
  no carry out
```

**Result:** `1100` = -4 (check: NOT(`1100`) = `0011`, add 1 = `0100` = 4, so the value is -4)

- Sign bit is 1, result is negative : **A < B**
- Carry out = 0

As you can see there are signals produced by subtraction that can be read in order to figure out how A and B are related to one another.

If we wanted to isolate the signals being read there would be three:

- ZERO - Whether the result of subtraction was all zeros
- SIGN - The MSB of the output, indicating if the result of subtraction was a negative number
- COUT - The final carry out of the system

The above signals can be used to tell the basic inequality relationships:

| A    | B    | -B   | A + (-B) | ZERO | SIGN | COUT | Case  |
| ---- | ---- | ---- | -------- | ---- | ---- | ---- | ----- |
| 0101 | 0101 | 1011 | 0000     | 1    | 0    | 1    | A = B |
| 0110 | 0010 | 1110 | 0100     | 0    | 0    | 1    | A > B |
| 0010 | 0110 | 1010 | 1100     | 0    | 1    | 0    | A < B |

ZERO can be turned into a single output signal by using a series of NOTS applied to each input before ANDing. This gives the following implemented inside of a 3-bit ALU:

![](../img/ALU_w_flags.png)

The additional outputs are called **flags** and are used to pass information about the result of certain operations to other parts of the CPU, namely the CU. 

Another instruction can be added to our hypothetical CU, CMP for comparison. When the CU reads the instruction CMP, it will discard the output produced by the ALU and instead read the flags. This gives the system the following possible instructions:

| Instruction | Op  | Cin | INVB |
| ----------- | --- | --- | ---- |
| AND         | 0   | 0   | 0    |
| ADD         | 1   | 0   | 0    |
| SUB         | 1   | 1   | 1    |
| CMP         | 1   | 1   | 1    |

Notice that the operations SUB and CMP have the same ALU input. Later when we design the CU, it will be shown that operations like CMP are used for control flow operations (like if statements) that require logical signals rather than full output. This will result in the CU needing additional flags to properly read these output flags only when CMP and other related instructions are given. So, while the operations SUB and CMP look similar to the ALU's point of view, it will have different effects within the wider CPU.

The way that the CU will read the result of the CMP instruction is as follows:

| Comparison | Condition        | Unsigned Flags  | Signed Flags    |
| ---------- | ---------------- | --------------- | --------------- |
| A = B      | Equal            | Z = 1           | Z = 1           |
| A ≠ B      | Not equal        | Z = 0           | Z = 0           |
| A > B      | Greater          | C = 1 and Z = 0 | Z = 0 and S = V |
| A ≥ B      | Greater or equal | C = 1           | S = V           |
| A < B      | Less             | C = 0           | S != V          |
| A ≤ B      | Less or equal    | C = 0 or Z = 1  | Z = 1 or S != V |

You may notice that there are two separate columns for unsigned or signed flags. The reason is that when A and B come in as inputs, they can either be interpreted either signed or unsigned, giving different results. For example, if the word length is 4-bits the bit string `1111` is read as 15 unsigned making it greater than `0000`. However, if `1111` is read within 2's complement its value is read as: NOT(`1111`) = 0000 + 1 = 1 -> -1, making it read as less than `0000`. So, depending on if the current values are read as signed or unsigned different signals must be read. One of these signals is the new V flag. The V flag is the overflow flag, used to indicate when an operation in 2's complement signed binary results in an overflow. This is distinct from the COUT flag for the carry out, which is used for seeing if unsigned arithmetic results in an overflow. 

V must be a detection of when a signed operation results in an overflow which happens when the carry in and carry out of the MSB ALU slice are different from each other. This is because the MSB of a number in 2's Complement represents the sign bit and overflows can only happen when the sign bits are the same.

- Both Positive:  MSB of both = 0
	- Can overflow positively
	- For example: 1 + 7 = 8
	- 0001 + 0111 = 0|1000 = -8 in 2's complement
```
  1110 <- Carries  
  0111
+ 0001
------
0|1000
^
Final Carry Out
```

	- This now appears as -8 rather than the expected 8 
	- If you compare the final carry to the one before it you will see they differ

- Both Negative MSB of both = 1
	- Can overflow negatively
	- For example: -1 + -8 = -9
	- 1111 + 1000 = 1|0111 = 7 in 2's complement
```
  0000 <- Carries  
  1111
+ 1000
------
1|0111
^
Final Carry Out
```

	- This now appears as 7 rather than the expected -9
	- If you compare the final carry to the one before it you will see they differ


Using this we can add a simple XOR to the Cin and Cout of the final ALU slice, giving the final ALU block diagram:

![](../img/ALU_w_flags_final.png)