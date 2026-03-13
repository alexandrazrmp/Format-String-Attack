//////////////////////Format String Attack//////////////////////

Report of exploit.py
Further commentary can be found in the script exploit.py

//////////////////////Idea

Taking advantage of variadic function printf being used as printf(message); (without specifying arguement type and size)

int main(int argc, char \*_ argv) {
if (argc != 2) {
printf("Usage: %s <prompt>\n", argv[0]);
return 1;
}
setresuid(0, 0, 0);
char buffer[strlen(argv[1]) + 1];
strcpy(buffer, argv[1]);
char _ message = calloc(strlen(argv[1]) + 1337, sizeof(char));
if (!message) {
printf("Memory allocation failed\n");
return 1;
}
sprintf(message, "Prompt received: %s!\n", argv[1]);
printf(message);
// I think I should remove the line below and will be safe. Will I?
process();
free(message);
return 0;
}

//////////////////////Workflow

1. Exploit Layout and shellcode initialization
   Created a layout for exploit.py with placeholder values ....
   Shellcode initialized with binary that executes /bin/sh and is derived from course's presentation slides.

2. Initially ran the program with different argv[1] inputs to get a vague idea on how the problem should be approached.
   ->input a:
   bot@a33502ca4f23:/workdir$ clawdbot a
   Prompt received: a!
   ->input "%s":
   bot@a33502ca4f23:/workdir$ clawdbot "%s"
   Prompt received: Prompt received: %s!
   !
   ->input "%s.%s":
   bot@a33502ca4f23:/workdir$ clawdbot "%s.%s"
   Prompt received: Prompt received: %s!
   .%s.%s!
   on the bottom 2 tests above i did come accross valid pointers that can be printed as strings of characters.
   for example with input "%s":
   Prompt received: ← literal part
   Prompt received: %s! ← printed by %s from stack memory
   !
   with input "%s%s":
   First %s printed:
   Prompt received: %s!
   Second %s printed:
   %s.%s!
   So the final output becomes:
   Prompt received: Prompt received: %s!
   .%s.%s!

3.

4. i achieved data exfiltration (read data from the stack i was not supposed to have read)

//////////////////////Exploit run:
