# Static Binary Analysis & scanf Logic Bypass

- **Lab Context:** TryHackMe — *Compiled*
- **Category:** Reverse Engineering & Binary Analysis
- **Target Binary:** Linux 64-bit ELF Executable (`Compiled.Compiled`)

## Overview

Inspecting a compiled 64-bit Linux executable with `strings` and `Ghidra` revealed how the program validates the user's password. Looking at the decompiled `main` function showed a `scanf()` format string (`DoYouEven%sCTF`) paired with `strcmp()` checks against `_init` and `__dso_handle`. Understanding how `%s` reads input in C explained why the obvious string failed and what input was actually needed to pass the check.

## Tools Used

- `file` — executable format and architecture check
- `strings` — extraction of readable text inside the binary
- `objdump` — basic disassembly check of the binary
- `Ghidra` — decompilation of the `main` function into readable C code

## Technical Walkthrough

### 1. File Check & Initial String Extraction

After downloading the challenge file and giving it execution permissions (`chmod +x`), `file` was used to check what kind of binary it was:

```bash
file Compiled.Compiled
```

The output showed a 64-bit ELF executable for x86-64. Running it prompted for a password and printed `Try again!` when given a random test string:

```bash
./Compiled.Compiled
Password: test
Try again!
```

Next, `strings` was run to see readable text stored inside the executable:

```bash
strings Compiled.Compiled
```

Along with standard compiler and linker names, several useful strings stood out:

```text
Password: 
DoYouEven%sCTF
__dso_handle
_init
Correct!
Try again!
```

A quick look at `objdump -d -M intel Compiled.Compiled` showed `main` calling `fwrite`, `__isoc99_scanf`, and `strcmp`, so `Ghidra` was used next to read the logic more clearly as C code.

### 2. Decompiling `main` in `Ghidra`

Opening the binary in `Ghidra` and checking the decompiled `main` function revealed the exact validation flow:

```c
undefined8 main(void) {
    int iVar1;
    char local_28[32];

    fwrite("Password: ", 1, 10, stdout);
    __isoc99_scanf("DoYouEven%sCTF", local_28);
    iVar1 = strcmp(local_28, "__dso_handle");
    if ((-1 < iVar1) && (iVar1 = strcmp(local_28, "__dso_handle"), iVar1 < 1)) {
        printf("Try again!");
        return 0;
    }
    iVar1 = strcmp(local_28, "_init");
    if (iVar1 == 0) {
        printf("Correct!");
    } else {
        printf("Try again!");
    }
    return 0;
}
```

Reading through `main` shows three clear steps:

1. **Reading input:** `__isoc99_scanf("DoYouEven%sCTF", local_28)` expects the input to start with `DoYouEven` and saves whatever matches `%s` into `local_28`.
2. **Decoy check (`__dso_handle`):** `strcmp(local_28, "__dso_handle")` returns `0` when both strings match. The `(-1 < iVar1) && (iVar1 < 1)` check is just another way of testing `iVar1 == 0`, which immediately prints `Try again!` and exits.
3. **Target check (`_init`):** `strcmp(local_28, "_init")` checks whether `local_28` matches `"_init"`. When `strcmp` returns `0`, the program prints `Correct!`.

### 3. Why `DoYouEven_initCTF` Failed

Looking at `"DoYouEven%sCTF"` and `"_init"`, the first logical guess is `DoYouEven_initCTF`. However, entering that string returns `Try again!`.

This happens because of how `scanf()` handles `%s` in C:

- **Greedy `%s` matching:** The `%s` specifier reads every non-whitespace character until it hits a space, tab, or newline. It does not stop when it encounters the literal letters `CTF` later in the format string.
- **What gets stored in `local_28`:** When given `DoYouEven_initCTF`, `%s` reads `_initCTF` as one single word instead of stopping before `CTF`, so `strcmp(local_28, "_init")` fails.

Leaving out the trailing `CTF` forces `scanf()` to stop right after `_init`, storing only `"_init"` inside `local_28`.

### 4. Verification

Running the executable again and entering the adjusted string passed the `strcmp` check and returned `Correct!`:

```bash
./Compiled.Compiled
Password: <REDACTED>
Correct!
```

## Mitigation

- **Do not hardcode passwords in binaries:** Plaintext strings and password checks compiled into an executable can be recovered with tools like `strings` and `Ghidra`.
- **Avoid relying on client-side validation:** Any authentication check performed locally inside a distributed binary can be inspected and bypassed by anyone with access to the file.
- **Validate sensitive inputs server-side:** Avoid fragile `scanf()` format patterns for password parsing and handle access checks on a trusted server rather than inside a local executable.
