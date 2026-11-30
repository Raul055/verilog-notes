___
> [[Index]]

Following the description for the Traffic Light example:

> [!info] Problem
> Design a traffic light controller for the intersection of street "$A$" and street "$B$". Each street has traffic sensors, which detect the presence of vehicles approaching or stopped at the intersection. $S_a = 1$ means a vehicle is approaching on street "$A$," and $S_b = 1$ means a vehicle is approaching on street "$B$". Street "$A$" is a main street and has a green light until a car approaches on "$B$." Then the lights change, and "$B$" has a green light. At the end of 50 seconds, the lights change back unless there is a car on street "$B$" and none on "$A$", in which case the "$B$" cycle is extended for 10 additional seconds. If cars continue to arrive on street "$B$" and no car appears on street "$A$", "$B$" continues to have a green light. When "$A$" is green, it remains green at least 60 seconds, and then the lights change only when a car approaches on "$B$".
> 
> The controller has 6 outputs (Ga, Ya, and Ra) drive the green, yellow and red lights on street "$A$", and (Gb, Yb, and Rb) drive the corresponding lights on street "$B$".

![[block-diagram-traffic.png | center]]
___
# FSM Design
The following corresponds to the FSM design of the proposed problem.

![[fsm-design-traffic.png | center]]
___
# Implementation
The following corresponds to the traffic light controller module.

```verilog
module traffic_light_controller
	(
		input clk,
		input reset,
		input Sa, Sb,
		output reg Ra, Ya, Ga,
		output reg Rb, Yb, Gb
	);
	
	// states
	reg [3:0] state_reg, state_next;
	localparam s0=0, s1=1, s2=2, s3=3, s4=4, s5=5, s6=6,
			   s7=7, s8=8, s9=9, s10=10, s11=11, s12=12;
	
	// sequential state register
	always @(posedge clk, posedge reset)
	begin
		if(reset)
			state_reg <= s0;
		else
			state_reg <= state_next;
	end
	
	// next state logic
	always @(*)
	begin
		state_next = state_reg;
		case(state_reg)
			// goto next state
			s0, s1, s2, s3, s4, s6, s7, s8, s9, s10:
				state_next = state_reg + 1;
			// exceptions 
			s5: if(~Sb)
					state_next = s5;
				else
					state_next = s6;
			s11: if (~Sa & Sb)
					state_next = s11;
				else if(Sa | ~Sb)
					state_next = s12;
			// back to beginning
			s12: state_next = s0;
			// default state
			default: state_next = s0;
		endcase
	end
	
	// output logic
	always @(*)
	begin
		Ra = 1'b0;
		Ya = 1'b0;
		Ga = 1'b0;
		Rb = 1'b0;
		Yb = 1'b0;
		Gb = 1'b0;
		case(state_reg)
			s0, s1, s2, s3, s4, s5:
				begin
					Ga = 1'b1;
					Rb = 1'b1;
				end
			s6:
				begin
					Ya = 1'b1;
					Rb = 1'b1;
				end
			s7, s8, s9, s10, s11:
				begin
					Ra = 1'b1;
					Gb = 1'b1;
				end
			s12:
				begin
					Ra = 1'b1;
					Yb = 1'b1;
				end
		endcase
	end
	
endmodule
```
___
# Testbench
The following module corresponds to the testbench of the module.
```verilog
// Timescale
`timescale 1ns/1ps

// Module
module traffic_light_controller_tb;
    reg clk, reset_n, Sa, Sb;
    wire Ra, Ya, Ga;
    wire Rb, Yb, Gb;
    
    localparam TIMEOUT=500_000; // Timeout
    
    // Instantiate uut
    traffic_light_controller CTRL0(
        .clk(clk),
        .reset_n(reset_n),
        .Sa(Sa),
        .Sb(Sb),
        .Ra(Ra),
        .Ya(Ya),
        .Ga(Ga),
        .Rb(Rb),
        .Yb(Yb),
        .Gb(Gb)
    );
    
    // To make the output of the simulator simpler to read
    // reduce the 6 different lights into light_A and light_B
    // with values R, Y, G
    wire [1:0] light_A, light_B;
    
    localparam  R = 0;
    localparam  Y = 1;
    localparam  G = 2;
    
    assign light_A = Ra? R: Ya ? Y: Ga? G: light_A;
    assign light_B = Rb? R: Yb ? Y: Gb? G: light_B;

    // Timeout
	initial begin
		#(TIMEOUT);
		$display("Timeout at %t", $time);
		$finish;
	end
    
    // clk
    localparam T = 10;
    always
    begin
        clk = 1'b0;
        #(T/2);
        clk = 1'b1;
        #(T/2);
    end
        
    initial
    begin
        // issue a quick reset for 2 ns
        reset = 1'b1;
        #2  
        reset = 1'b0;
        
        // No cars at either streets        
        Sa = 0;
        Sb = 0;
        
        #80;
        
        // No cars at A, Some cars at B
        Sa = 0;
        Sb = 1;
        #100
        
        // Cars at both streets
        Sa = 1;
        Sb = 1;
        #300;
        
        // Car appears at B, then no cars at either streets
        Sa = 0;
        Sb = 1;     
        #20;
        Sb = 0;
        Sa = 0;
       
        #300 $stop;
     end
        
endmodule
```