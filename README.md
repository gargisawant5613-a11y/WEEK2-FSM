# WEEK2-FSM

# CLOCK ALWAYS BLOCK AND RESET
SYNTAX : 
always @(posedge clk or posedge reset)
begin
    if (reset)
        state <= S_MAIN_GREEN;
    else
        state <= next_state;
end

# Blocking vs Non-Blocking Assignments
SYNTAX : 
# BLOCKING 
always @(*)
begin
    next_state = S_MAIN_GREEN;

    if (timer_done)
        next_state = S_MAIN_YELLOW;
end
# NON-BLOCKING
always @(posedge clk)
begin
    state <= next_state;
end

# TESTBENCH PROGRAM
`timescale 1ns/1ps

module tb_traffic_light;

reg clk;
reg reset;

wire [1:0] main_light;
wire [1:0] side_light;

// Instantiate FSM
traffic_light_fsm #(
    .MAIN_GREEN_TIME(5),
    .MAIN_YELLOW_TIME(2),
    .SIDE_GREEN_TIME(5),
    .SIDE_YELLOW_TIME(2)
) dut (
    .clk(clk),
    .reset(reset),
    .main_light(main_light),
    .side_light(side_light)
);

// Generate waveform
initial begin
    $dumpfile("dump.vcd");
    $dumpvars(0, tb_traffic_light);
end

// Clock generation
initial begin
    clk = 0;
    forever #5 clk = ~clk;
end

// Reset and simulation
initial begin
    reset = 1;
    #12;
    reset = 0;

    #150;
    $finish;
end

// Display output
initial begin
    $monitor("Time=%0t | Main Light=%b | Side Light=%b",
              $time, main_light, side_light);
end

endmodule

# DESIGN CODE


`timescale 1ns/1ps

module traffic_light_fsm(
    input clk,
    input reset,
    output reg [1:0] main_light,
    output reg [1:0] side_light
);

// Light encoding
parameter RED    = 2'b00;
parameter YELLOW = 2'b01;
parameter GREEN  = 2'b10;

// Timing parameters
parameter MAIN_GREEN_TIME  = 5;
parameter MAIN_YELLOW_TIME = 2;
parameter SIDE_GREEN_TIME  = 5;
parameter SIDE_YELLOW_TIME = 2;

// FSM state encoding
parameter S_MAIN_GREEN  = 2'b00;
parameter S_MAIN_YELLOW = 2'b01;
parameter S_SIDE_GREEN  = 2'b10;
parameter S_SIDE_YELLOW = 2'b11;

// State registers
reg [1:0] state, next_state;

// Individual counters
reg [31:0] main_green_count;
reg [31:0] main_yellow_count;
reg [31:0] side_green_count;
reg [31:0] side_yellow_count;


// 1. STATE REGISTER BLOCK
always @(posedge clk or posedge reset)
begin
    if (reset)
        state <= S_MAIN_GREEN;
    else
        state <= next_state;
end


// 2. COUNTER BLOCK
always @(posedge clk or posedge reset)
begin
    if (reset) begin
        main_green_count  <= 0;
        main_yellow_count <= 0;
        side_green_count  <= 0;
        side_yellow_count <= 0;
    end
    else begin
        case (state)

            S_MAIN_GREEN: begin
                main_green_count <= main_green_count + 1;
                main_yellow_count <= 0;
                side_green_count <= 0;
                side_yellow_count <= 0;
            end

            S_MAIN_YELLOW: begin
                main_green_count <= 0;
                main_yellow_count <= main_yellow_count + 1;
                side_green_count <= 0;
                side_yellow_count <= 0;
            end

            S_SIDE_GREEN: begin
                main_green_count <= 0;
                main_yellow_count <= 0;
                side_green_count <= side_green_count + 1;
                side_yellow_count <= 0;
            end

            S_SIDE_YELLOW: begin
                main_green_count <= 0;
                main_yellow_count <= 0;
                side_green_count <= 0;
                side_yellow_count <= side_yellow_count + 1;
            end

            default: begin
                main_green_count <= 0;
                main_yellow_count <= 0;
                side_green_count <= 0;
                side_yellow_count <= 0;
            end

        endcase
    end
end


// 3. NEXT STATE LOGIC
always @(*)
begin
    next_state = state;

    case (state)

        S_MAIN_GREEN:
            if (main_green_count >= MAIN_GREEN_TIME-1)
                next_state = S_MAIN_YELLOW;

        S_MAIN_YELLOW:
            if (main_yellow_count >= MAIN_YELLOW_TIME-1)
                next_state = S_SIDE_GREEN;

        S_SIDE_GREEN:
            if (side_green_count >= SIDE_GREEN_TIME-1)
                next_state = S_SIDE_YELLOW;

        S_SIDE_YELLOW:
            if (side_yellow_count >= SIDE_YELLOW_TIME-1)
                next_state = S_MAIN_GREEN;

        default:
            next_state = S_MAIN_GREEN;

    endcase
end


// 4. OUTPUT LOGIC (MOORE FSM)
always @(*)
begin
    main_light = RED;
    side_light = RED;

    case (state)

        S_MAIN_GREEN: begin
            main_light = GREEN;
            side_light = RED;
        end

        S_MAIN_YELLOW: begin
            main_light = YELLOW;
            side_light = RED;
        end

        S_SIDE_GREEN: begin
            main_light = RED;
            side_light = GREEN;
        end

        S_SIDE_YELLOW: begin
            main_light = RED;
            side_light = YELLOW;
        end

        default: begin
            main_light = RED;
            side_light = RED;
        end

    endcase
end

endmodule

