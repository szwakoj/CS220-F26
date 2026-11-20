# Circuits 4: Memory Latches and Flip-Flops 

The circuit that we were designing previously could be described as a basic calculator rather than a full computer. Results are calculated so long as an input number is given over the wires and is lost when the inputs are changed. In order for a full CPU to be created we not only need basic operations, but also a means of storing information for those operations to work on. This lesson will cover the basic circuits behind memory, as well as begin to explain the various levels of memory within a CPU. 

## Turing Tape Realized

Recall the Turing Machine yet again:

![A computational model of a Universal Turing Machine. It features a read/write head that is informed by a finite state machine. The head is pointing to an infinite tape of cells that can take on the value from a finite alphabet. The head is able to be moved left/right.](../img/Turing-machine.png)


So far the main circuits we have covered (gates, adders, MUXs, ALUs) would exist within the "finite state machine" in the above image. They represent the part of the Turing machine that understand and execute operations. However, the inputs, outputs, and the code for the operations all exist as information on the infinite tape.

The idea of the infinite tape is that a computer needs to operate on information that will exist between computational steps. Without this, advance level computations become difficult or impossible. Looping, ordered operations, variables, and algorithms all become impossible without some way of storing a state between operations. 


![](../img/logic_types.png)

**Combinational logic** refers to digital logic where a circuit's output depends on the inputs and are generated instantaneously on them. These have been the family of circuits covered previously and they are characterized by having no memory and ideally are single cycle execution. 

An example of a combinational logical circuit is the adders from the previous lesson. If we stop giving or change the input number as a signal the output is destroyed and there is no record of the operation. Also, when the original input number is returned the exact same answer will be output with no effect from the momentary change.

**Sequential logic** conversely is based on the present value of the input signal as well as the sequence of past inputs. This present value of input and the input history are components of the **state** of the sequential system and is the memory that is operated on. 

A simple example of a sequential logic circuit is channel selector buttons on TVs. When the UP channel button is pressed when the channel is 5, it will then display channel 6. If UP is pressed again the screen will display channel 7, and so on. What channel is show when UP is pressed depends on the current channel being viewed. This current channel represents the state within the sequential circuit and what channel it is currently on depends on the sequence of inputs given up until that moment. 

This notion of state is what we are aiming to implement in our next set of circuits. The state of a system is the current pieces of information within the system at the current step that were produced from the previous. It is "remembered" information that the system mutates in order to carry complex computations over time. In order for information to be held, there needs to be some physical space that it takes up, without it there is nothing to persist through time (data must be held somewhere). As such, we will focus on circuits that give a place for information to be written to that will not be lost or changed without the system deciding to. 

So now the question is: How do we allow circuits to remember information? The answer: feedback.

Notice that in the difference between combinatorial and sequential logic is whether there is information that is being fed back into the combinatorial parts of the system. This is how we will implement memory, by taking partial outputs from our basic circuits, storing them over time, and then re-feeding that information back into the system for more processing. This feedback will be visible in the first memory circuit we will be covering, the SR-Latch.


## The SR-Latch

The SR-Latch is a memory circuit that can store a single bit of information. It is implemented using logic gates like so:

![](../img/SR_latch.png)

It can be read as:
- Q = Set NOR NOT(Q)
- NOT(Q) = Reset NOR Q
- Where Q is the value that is stored in the circuit

This gives the following truth table with associated  state labels:

| S   | R   | $Q_t$     | State   |
| --- | --- | --------- | ------- |
| 0   | 0   | $Q_{t-1}$ | Hold    |
| 0   | 1   | 0         | Reset   |
| 1   | 0   | 1         | Set     |
| 1   | 1   | X         | INVALID |


You can see that feedback is the core principle being exploited here in order to allow for Q to store a value.
