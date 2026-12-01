___
> [[Index]]

We can add a **synchronizer** to the previous button implemented in [[Buttons (Debouncing & Edge Detection)]]. For it, we implement the `synchronizer` module.

First, we implement the `synchronizer` module.
```verilog
module synchronizer
	#(parameter STAGES=2)
	(
		input clk,
		input reset,
		input D,
		output Q
	);
	
	reg [STAGES-1:0] Q_reg;
	always @(posedge clk, posedge reset)
	begin
		if(reset)
			Q_reg <= 'b0;
		else
			Q_reg <= {D, Q_reg[STAGES-1:1]};
	end
	
	assign Q = Q_reg[0]

endmodule
```

With it, we can modify the `button` module by adding our synchronizer.

```verilog
module button
	(
		input clk,
		input reset,
		input noisy,
		output debounced,
		output p_edge,
		output n_edge,
		output _edge
	);
	
	// 2-stage synchronizer
	synchronizer #(.STAGES(2)) SYNCH0(
		.clk(clk),
		.reset(reset),
		.D(noisy),
		.Q(synch_noisy)
	);
	
	// For clean button
	debouncer_delayed DD0(
		.clk(clk),
		.reset(reset),
		.noisy(synch_noisy),
		.debounced(debounced),
	);
	
	// For edge detection from clean button
	edge_detector ED0(
		.clk(clk),
		.reset(reset),
		.level(debounced),
		.p_edge(p_edge),
		.n_edge(n_edge),
		._edge(_edge)
	);

endmodule
```
___