Welcome to the FIBlock wiki!

FIBlock (Fault Injection Block) for MATLAB Simulink models.

Fault Injection Block enable conduction of the fault injection experiments in MATLAB Simulink models for the model-based safety assessment.
[Detailed article](https://flatag.tech/fiblock.html)

[FIBlock page at Mathworks website](https://www.mathworks.com/matlabcentral/fileexchange/75539-fault-injection-block-fiblock/)

Failure rate distribution is not supported yet! Bit flips, Time delay, and Noise faults may have some bugs :D

In different FIBlock instances, the 'name' of the block in GUI must be different (must be an integer number).

In FIBlock GUI you can specify:

**1. Types of fault.**
* _Stuck-at:_ the block output stays constant, preserving the latest correct value before the error occurrence;
* _Package drop:_ the correct output is replaced by the specified Value, emulating a package drop;
* _Bias/Offset:_ the defined positive or negative Bias value is added to the block output; 
* _Noise:_ a random noise value is added. The Boundaries are defined as the percentage of the correct value; 
* _Time delay:_ a delay is introduced into the signal. During the delay the value is same as was before the fault activation;
* _Bit flips:_ the defined Number of bits are inverted in the binary representation of the correct value.

**2. Fault events.** 
* _Failure probability:_ errors are injected based on the constant failure probability for each executionof the block function;
* _Mean Time to Failure:_ errors are injected according to the specified MTTF, normal distribution.

**3. Fault effects.**
* _Once:_ an error appears only one time during a simulation;
* _Constant time:_ the block produces erroneous output during the specified time period;
* _Infinite time:_ the block produces erroneous output until the end of the simulation;
* _Mean Time to Repair:_ normally distributed MTTR regulates the time of the error effect.

FIBlock also supports, what I call, a chained fault injection. Second output of a FIBlock emits a trigger flag.
This output signal could be connected to the second input of other FIBlock.
In case of the fault injection, emitted trigger flag connected to the different FIBlock, will force trigger the fault injection in the last one.


Made By Tagir Fabarisov, TU Dresden 2020, GNU General Public License v3.0