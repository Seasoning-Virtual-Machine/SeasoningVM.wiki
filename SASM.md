# What is SASM?
SASM is the form of assembly code used on the Seasoning Virtual Machine. It simply stands for "Seasoning Assembly", and like all assembly languages, it's quite verbose to write in, very strict, and in this day and age, not the best language to write in.

# Then why use SASM?
The idea is to not use SASM, at least, not for you, the user, to use SASM. SASM is a language that is used elsewhere to ease development and debugging.

# So, why does SASM exist?
SASM exists as a way ease early development of the virtual machine, as writing in SASM is a lot quicker than Binary. SASM is also the language that all languages written to work on the virtual machine should compile to, instead of directly to Binary.

Compiling to SASM means that most of the code written in SASM and in languages above it should always work on the machine, even if the Binary values of the codes change - your compiled program will be in SASM, and the virtual machine will handle the Binary conversion.

# SASM OPCODE's
Being an ASM language, SASM has quite a few OPCODE's to perform different actions.

### Stack Modifications:
- `PUSH` - Pushes a value onto the stack.
### Stack Movement:
- `JUMP` - Jumps to a location in the stack.
### Arithmetic Operators:
- `ADD` - Adds the values in the stack.
- `SUB` - Subtracts the values in the stack.
- `MUL` - Multiplies the values in the stack.
- `DIV` - Divides the values in the stack.
- `MOD` - Finds the remainder of a division of the values in the stack.
### Other:
- `HALT` - Stops the program.

# Writing SASM
If you ever find that you need to write SASM or edit a piece of SASM code, it should be fairly easy, given that you know what each OPCODE does, and that you can read English. Though, it might be a nice idea to leave a few comments in your SASM for later, or for others, using a semi-colon to start the comments.