___
> [[Index]]

# Metastability
Flip-flops are subject to a condition called **metastability**, which can happen when an input signal such as data or reset changes at nearly the same time as an active clock edge. When this happens, the state of the input signal is unclear at the moment it is sampled, causing the output to issue invalid logic levels or oscillate and take longer than normal to settle to a final valid, but unpredictable state. Theoretically, the settling time is not bounded.

![[metastability-1.png | center]]

___
# Synchronizers
A synchronizer is a digital circuit that converts an asynchronous signal from a different clock domain into the recipient clock domain so that it can be captured without introducing any metastability failure. However, the introduction of synchronizers does not totally guarantee prevention of metastability. It only reduces the chances of metastability by a huge factor.

![[synchronizers-1.png| center]]

There are many ways to implement a synchronizer. A **flip-flop based synchronizer** is the most simple and most common synchronization scheme, and consists of two or more flip-flops in chain working on the destination clock domain. This approach allows for an entire clock period for the first flop to resolve metastability.

![[synchronizers-2.png| center]]

The input to the first stage is asynchronous to the destination clock. So, the output of first stage ($Q_1$) might go *metastable* from time to time. However, as long as *metastability* is resolved before next clock edge, the output of second stage ($Q_2$) should have valid logic levels. Thus, the asynchronous signal is synchronized with a maximum latency of 2 clock cycles.

![[synchronizers-3.png | center]]

Theoretically, it is still possible for the output of first stage to be unresolved before it is to be sampled by second stage. In that case, output of second stage will also go metastable. If the probability of this event is high, then you need to consider having a three stage synchronizer.
___