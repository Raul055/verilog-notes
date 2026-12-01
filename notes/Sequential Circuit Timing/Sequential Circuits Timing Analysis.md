___
> [[Index]]

When doing timing analysis, it is important to identify the different paths from the circuit worked on. Digital circuit design paths primarily refer to the signal routes and logical stages that determine performance, timing, and physical layout. For example:
- Register to register (i.e. FF to FF)
- Primary input to register (i.e. input to FF)
- Register to primary output (i.e. FF to output)
- Input to output (i.e. no FF)

![[timing-analysis-1.png | center]]

___
# Register to Register
Register to register paths are the primary focus of timing analysis in synchronous digital circuit design, as they define the critical constraints for system performance.

![[register-to-register.png| center]]

These paths consist of a launching register, a combinational logic section, and a capturing register, where the clock-to-Q delay, setup time, and hold time of the registers must satisfy the propagation delay of the logic between them.
___
## Setup Time Constraint
The setup time constraint ensures that the data launched from a source register arrives at the destination register early enough to meet this requirement.

![[verilog-notes/data/img/notes/Sequential Circuit Timing/Sequential Circuits Timing Analysis/setup-time-constraint.png| center]]

The previous image is the timing diagram showing only the maximum delay
through the path, indicated by the blue arrows. To satisfy the setup
time of R2, D2 must settle no later than the setup time before the next
clock edge. Hence, we find an equation for the minimum clock period:
$$ T_c \ge t_{eq} + t_ {pd} + t_{setup} $$
$$ f_c = \frac{1}{T_c}$$
Moreover, the flip-flop **clock-to-Q** propagation delay and setup time, $t_{pcq}$ and $t_{setup}$, are specified by the manufacturer. Hence, we can rearrange to solve for the maximum propagation delay through the combinational logic, which is usually the only variable under the control of the individual designer.
$$ t_{pd} \le T_c - (t_{pcq} + t_{setup})$$
___
## Hold Time Constraint
Hold time constraint refers to the minimum interval after the active clock edge during which the input data must remain stable. If data changes too quickly after the launch edge and arrives at the capture flop before its internal sampling latch has finished holding, the capture flop can sample a corrupted value.

![[verilog-notes/data/img/notes/Sequential Circuit Timing/Sequential Circuits Timing Analysis/hold-time-constraint.png| center]]

The register R2 in the image also has a *hold time constraint*. Its
input, D2, must not change until some time, thold, after the rising edge of the clock. D2 might change as soon as $t_{ccq} + t_{cd}$ after the rising edge of the clock. Hence, we find:
$$ t_{cqq} + t_{cd} \ge t_{hold} $$
Again, $t_{ccq}$ and $t_{hold}$ are characteristics of the flip-flop that are usually outside the designer’s control. Rearranging, we can solve for the minimum contamination delay through the combinational logic:
$$ t_{cd} \ge t_{hold} - t_{ccq}$$
In such a case, $t_{cd} = 0$ because there is no combinational logic between flip-flops, we obtain:
$$ t_{hold} \leq t_{ccq}$$
In other words, a reliable flip-flop must have a hold time shorter than its contamination delay. Often, flip-flops are designed with $t_{hold} = 0$, so that the last equation is always satisfied. In general, a reliable flip-flop will follow:
$$ t_{hold} \ll t_{cqq}$$
___
# Timing Analysis Example
Consider the following circuit and determine the *maximum clock frequency* and whether any *hold time violations* could occur:

![[verilog-notes/data/img/notes/Sequential Circuit Timing/Sequential Circuits Timing Analysis/timing-analysis-example.png| center]]

The critical path occurs when $B=1$, $C=0$, $D=0$, and $A$ rises from 0 to 1, triggering n1 to rise, $X'$ to rise and $Y'$ to fall. This path involves three gate delays. For the critical path, we assume that each gate requires its full propagation delay. $Y'$ must setup before the next rising edge of the CLK. Hence, the minimum cycle time is:
$$T_c \ge t_{pcq} + t_{pd} + t_{setup}$$
$$T_c \ge 80 + 3(40) + 50 = 250 \space ps$$
$$ f_c \le 4 \space GHz$$
A short path occurs when $A = 0$ and $C$ rises, causing $X'$ to rise. For the short path, we assume that each gate switches after only a contamination delay. This path involves only one gate delay, so it may occur after $t_{ccq} + t_{cd} = 30 + 25 = 55 \space ps$. But recall that the flip-flop has a hold time of $60 \space ps$, meaning that $X'$ must remain stable for $60 \space ps$ after the rising edge of CLK for the flip-flop to reliably sample its value. In this case, $X' = 0$ at the first rising edge of CLK, so we want the flip-flop to capture $X = 0$. Because $X'$ did not hold stable long enough, the actual value of $X$ is unpredictable. The circuit has a hold time violation and may behave erratically at any clock frequency.

## Correcting the hold time violation
A proposed correction is the additions of **buffers** to fix the *hold time violation*.

![[hold-time-violation.png | center]]

In here, the critical path from $A$ to $Y$ is unaffected, because it does not pass through any buffers. Therefore, the maximum clock frequency is still $4 \space GHz$. However, the short paths are slowed by the contamination delay of the buffer. Now $X'$ will not change until $t_{ccq} + 2t_{cd} = 30 + 2(25) = 80 \space ps$. This is after the $60 \space ps$ hold time has elapsed, so the circuit now operates correctly.
___