# AVR Emulator

## Task and idea.
#### Task:

I had to create a format in which we can describe AVR-microcontroller commands and make an emulator, which takes the desctiption and execute commands using it. Emulator also have to return some information about executing.

#### Idea:
Emulator can calculate some simple actions -- set values, check a condition, calculate ariphmetic expressions. Using these actions we can create all other commands.

## Description of solution.
An emulator reads a description of commans and for each name remembers arguments and instructions. Then reads file with a code and remembers for each line name of command in it and given values.
Than called method, which executes commands line by line. The method returns which line should we go next.<br><br>
Inside - making an unordered_map, which remembers value of argument by its name. Then needed actions are performing.<br><br>
Each action is a condition (not always), an expression and where should we put a result. <br><br>
So in any action - calculation a condition, calculation right part of expression and putting the result to the left part.<br><br>
After executing a command program counter increases and returns value to main.
## Desctiption of building, testing. Some exhamples.
The information we can take during the running is time of workingm, which registers and how were changed. Also we can stop after definied lines and ask an info after stopping.<br><br>

make - build, ./avr - run <br>
make clean - deleting *o, avr <br> <br>

#### Format of description for emulator:<br><br>

First line - memory size in bytes, mininum is 64, so if you give less it'll be 64 anyway. <br><br>
Second line - time in milliseconds for one tact.<br><br>

Then lines with commands: Name, space, arguments divided by commas or "-" if no arguments, then instructions, divided by commas. In the end - how much tact is the command executed.<br>
Description ends with a new line.<br><br>

All commands' names are different.<br><br>

Arguments - registers' numbers or constants.<br>
Registers - two symbols: "R" + one small letter (ex: Rr, Rd).<br>
Constants - K8 (8 bit), K6(6 bit), b(3 bit), s(3 bit), P(6 bit), k(unnknown), q(6 bit).<br><br>

Actions - left part, "=", right part. May be a condition: if(*expression*), 0 - false, not 0 - true. <br><br>

May set a value in registers by number, in paired-registers, in definited bits, in flags C, Z, N, V, S, H, T, I, in memory by adress, in program counter, in stack.<br><br>

Value or condition - expression with everything above and with constants or just numbers. <br><br>

#### Code format:<br>
New command - new line<br>
Command - name, space, argument divided by commas. May be a constant expression (ex: 2 + 2).<br><br>

Operations: +, -, *, /, |, &, ||, &&, ==, <, >, !, ~, ^. No unary minus, use 0-x for it. <br><br>

### Tests
make test - build unit-tests.<br>
./bin/test - run unit-tests. <br>
If complete - "All tests passed.", <br>
If no - how much errors, where exactly they are.<br>
<br>
Two functional tests - just commands for usual microcontroller and Fibonacci numbers.<br>
Run (build- make):<br>
./avr -test f_test/input<br>
./avr -test f_test/input_fib<br>

In f_test/output - a result.<br>
Expected for first test - f_test/output_res, for second - f_test/output_fib_res.<br>

Working code is on branch_with_project<br>
<br>