___
> [[Index]]

Flip-flop timing parameters define the maximum clock speed of every synchronous digital system. Violating setup time or hold time in D FF causes *metastability*, a state that can paralyze an entire CPU pipeline for nanoseconds or longer.

![[ff-timing-parameters.png| center]]

- **Setup time ($t_{setup}$)**: is the minimum time the data input must be held stable before the clock edge to ensure that the data will be reliably sampled.
- **Hold time ($t_{hold}$)**: is the minimum time the data input must remain stable after the clock active edge to ensure that the data will be reliably sampled.
- **Aperture ($t_{setup} + t_{hold}$)**: is the sum of setup and hold time. The data input should be held steady throughout this time period.
- **Contamination delay ($t_{cqq}$)**: is the minimum time from a clock edge until the output starts to change.
- **Propagation delay ($t_{p}$ or $t_{pcq}$)**: is the time a flip-flop takes to change its output after the clock edge.

Usually, these timing parameters are embedded into the datasheet. For example, checking the **SN7474** datasheet:

![[sn7474-datasheet.png| center]]

![[sn7474-datasheet-2.png| center]]
___