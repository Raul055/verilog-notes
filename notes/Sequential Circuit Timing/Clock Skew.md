___
> [[Index]]

The time difference in clock arrival between the source flop and the destination flop. It can be caused by the long system wires from the clock to flop A and B. There will be a mismatch in the timing because signals can not arrive at the same time on all flops. Some causes of clock skew are:
- Different clock path lengths
- Noise on the clock path
- Clock gating

![[clock-skew-1.png| center]]
___
# Updated Timing Diagram
We can integrante the clock skew into our timing diagram.

![[timing-diagram-clock-skew.png| center]]

We can consider any skew in $t_{skew}$, but usually, for timing analysis, we only consider the **worst case scenario**. For example, if we care for contamination delay, we usually consider the earliest skew, or for propagation delay, we usually consider the last skew.
___
# Setup Time Constraint
Consider the following:

![[setup-time-constraint.png| center]]

In the worst case, R1 receives the latest skewed clock and R2 receives the earliest skewed clock, leaving as little time as possible for data to propagate between the registers. The data propagates through the register and combinational logic and must setup before R2 samples it. Hence, we infer that:
$$ T_c \ge t_{pcq} + t_{pd} + t_{setup} + t_{skew}$$
$$ t_{pd} \le T_{c} - (t_{pcq} + t_{setup} + t_{skew}) $$
___
# Hold Time Constraint
Consider the following:

![[verilog-notes/data/img/notes/Sequential Circuit Timing/Clock Skew/hold-time-constraint.png| center]]

In the worst case, R1 receives an early skewed clock, CLK1, and R2 receives a late skewed clock, CLK2. The data zips through the register and combinational logic but must not arrive until a hold time after the late clock. Thus, we find that:
$$ t_{ccq} + t_{cd} \ge t_{hold} + t_{skew}$$
$$ t_{cd} \ge t_{hold} + t_{skew} - t_{ccq} $$
___
# Timing Analysis Example
Revisiting the previous example from [[Sequential Circuits Timing Analysis]], we add $t_{skew}$.

![[verilog-notes/data/img/notes/Sequential Circuit Timing/Clock Skew/timing-analysis-example.png]]

The critical path remains the same, but the setup time is effectively increased by the skew. Hence, the minimum cycle time is:
$$ T_c \ge t_{pcq} + t_{pd} + t_{setup} + t_{skew} = 80 + 3(40) + 50 + 50 = 300 \space ps$$
$$ f_c \le 3.33 \space GHz$$
The short path also remains the same at $55 \space ps$. The hold time is effectively increased by the skew to $60 + 50 = 110 \space ps$, which is much greater than $55 \space ps$. Hence, the circuit will violate the hold time and malfunction at any frequency. The circuit violated the hold time constraint even without skew. Skew in the system just makes the violation worse.
## Correcting the hold time violation
To fix the problem, even more buffers could be inserted. Buffers would need to be added on the critical path as well, reducing the clock frequency. Alternatively, a better flip-flop with a shorter hold time might be used.
___
# Clock Tree
A clock tree is a clock distribution network within a system or hardware design. It includes the clocking circuitry and devices from clock source to destination.

![[clock-tree.png| center]]

The complexity of the clock tree and the number of clocking components used depends on the hardware design. Since systems can have several ICs with different clock performance requirements and frequencies, a “clock tree” refers to the various clocks feeding those ICs.

It’s often the case that a single reference clock will be cascaded and synthesized into many different output clocks, resulting in a diagram that looks a bit like a sideways tree trunk. The “trunk” is the reference clock and the “branches” are the various output clocks.
___