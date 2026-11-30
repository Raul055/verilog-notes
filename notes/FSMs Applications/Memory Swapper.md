___
> [[Index]]

# Register File
A register file is an array of addressable registers which has two or more ports that allow concurrent reading and writing of registers in the array. Reading is ***nondestructive***, meaning that the act of reading does not alter the stored data.

![[register-file.png | center]]

Each port is either a write port or a read port, with input and output signals relevant to the port function. All ports have address inputs that specify the register to be accessed. Write ports also have data inputs that specify the value to be written to the register, and a _write enable_ input that allows the data to be written. Read ports have data outputs that convey the register's output value.
___
# Implementation
Basically, the circuit overview goes as it follows.

![[circuit-overview.png| center]]

Basically, this memory swapper has four essential states:
1. **Idle state**: nothing happens.
2. **Read A state** : `sel` picks `address_A` on the read mux, so `data_r` outputs the value at A.
3. **Read B / write A state**: the read address moves to B, while the write address is set to A. `data_w` mux input 1 feeds `data_r` back into the memory's write data, and `WE` is forced to 1. So the old value of B is written into A.
4. **Write B state**: the value originally from A must be written into B.
Also, it can be seen as:
- Idle
- `store *A -> 0x00`
- `copy *B -> &A`
- `copy *0x00 -> &B`
## FSM Controller Design
The following corresponds to the design of the FSM Controller.

![[fsm-controller.png | center]]

## Module
The following corresponds to the `register file` module.
```verilog
module reg_file
	#(
		parameter ADDR_WIDTH=7,
		parameter DATA_WIDTH=8
	);
	(
		input clk,
		input we,
		input [ADDR_WIDTH-1:0] address_w, address_r,
		input [DATA_WIDTH-1:0] data_w,
		output [DATA_WIDTH-1:0] data_r
	);
	
	reg [DATA_WIDTH-1:0] memory [0:2**ADDR_WIDTH-1];
	
	always @(posedge clk)
	begin
		// Synchronous write port
		if (we)
			memory[address_w] <= data_w;
	end
	
	// Asynchronous read port
	assign data_r = memory[address_r];

endmodule
```

The following module corresponds to the `FSM Controller`.

```verilog
module swap_fsm
	(
		input clk,
		input reset,
		input swap,
		output w,
		output [1:0] sel
	);
	
	reg [1:0] state_reg, state_next;
	parameter s0=0, s1=1, s2=2, s3=3;
	
	// Sequential state register
	always @(posedge clk, posedge reset)
	begin
		if (reset)
			state_reg <= s0;
		else
			state_reg <= state_next;
	end
	
	// Next state logic
	always @(*)
	begin
		state_next = state_reg;
		case(state_reg)
			s0: if(~swap) state_next = s0;
				else      state_next = s1;
			s1: state_next = s2;
			s2: state_next = s3;
			s3: state_next = s0;
			default: state_next = s0;
		endcase
	end
	
	// Output logic
	assign sel = state_reg;
	assign w = (state_reg != s0);

endmodule
```

Additionally, the following module condenses all the last modules into the `Memory Swap` module, also using the `mux_4x1_nbit` multiplexer module from [[Multiplexers]].

```verilog
module swap_reg_file
	#(
		parameter ADDR_WIDTH=7,
		parameter DATA_WIDTH=8
	)
	(
		input clk,
		input reset,
		input [ADDR_WIDTH-1:0] addres_w, address_r,
		input [DATA_WIDTH-1:0] data_w,
		output [DATA_WIDTH-1:0] data_r,
		// for swap func
		input [ADDR_WIDTH-1:0] address_A, address_B,
		input swap
	);
	
	wire [1:0] sel;
	wire w;
	wire [ADDR_WIDTH-1:0] MUX_READ_f, MUX_WRITE_f;
	
	// instantiate reg file
	reg_file #(.ADDR_WIDTH(ADDR_WIDTH), .DATA_WIDTH(DATA_WIDTH)) REG_FILE (
		.clk(clk),
		.we(w ? 1'b1: we),
		.address_w(MUX_WRITE_f),
		.address_r(MUX_READ_f),
		.data_w(w ? data_r: data_w),
		.data_r(data_r)
	);
	
	// fsm
	swap_fsm FSM0 (
		.clk(clk),
		.reset(reset),
		.swap(swap),
		.w(w),
		.sel(sel)
	);
	
	// mux
	mux_4x1_nbit #(.N(ADDR_WIDTH)) MUX_READ (
		.w0(address_r),
		.w1(address_A),
		.w2(address_B),
		.w3('b0),
		.s(sel),
		.f(MUX_READ_f)
	);

endmodule
```
___