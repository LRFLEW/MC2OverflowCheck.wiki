This is an explanation of how the provided sample for the exploit works. Make sure to read the [About page](https://github.com/LRFLEW/MC2OverflowCheck/wiki/About-the-Exploit) before this. You should also have a basic understanding of x86 assembly to follow along. Specifically, you should understand registers, the stack, and the instructions `pop`, `mov`, `jmp`, `ret`, and `call`. This document will be using the Intel syntax for x86.

## Summary

The payload presents the user a message box with a custom message and safely closes the program. To make the message box visible, the fullscreen window needs to be destroyed first.

A goal with this sample was to make it work without assuming what address the stack pointer is at. This was so that it had a better chance of working on all versions of the executable, including versions that ran DRM code when launching the game that might affect the stack pointer. This also means that the sample works when replacing other dat files, including `streams_pc.dat` and the files in the `texture_x` and `city` folders.

## Breakdown

The payload works by writing addresses to the stack, and jumping to the addresses with `ret` instructions. The payload repeatedly jumps near the end of functions in the game that contain the instructions that need to be executed. Data from the payload is popped from the stack and used with `pop` and `ret` instructions.

The payload starts with 256 bytes of padding. This is to fill up the comment buffer. The payload was placed in the comment field because it requires less data to override the return address, and because the field is usually skipped by most Zip parsers, so the garbage-looking data is less likely to confuse any Zip extractor.

The buffer overflow happens in the procedure `sub_5FD3A0`. The end of that procedure looks like this:

```Assembly
.text:005FD899                 add     esp, 0x364
.text:005FD89F                 ret     8
```

The instruction at address `0x005FD899` moves the stack pointer to the end of the comment buffer. The subsequent `ret` instruction jumps to the address in the first 4 bytes that overflow from the comment buffer. The `8` in the `ret` instruction means that two arguments (totaling 8 bytes) are popped from the stack after the return address, which the payload needs to account for. The second argument is not used after the buffer overflow, so it can be overwritten by any value. The first argument is the filename being read, which is used in a call to a logging function. This argument can be set to null or any null-terminated string in memory. The payload points the value to a string in the game data with the value `"assets_p.dat"`, so the log message looks identical to what it prints when reading a normal `assets_p.dat` file.

The first bytes after the padding are `89 11 40 00  38 D4 62 00  00 00 00 00  00 00 00 00`. The second and third 4-byte values are the overwritten arguments to `sub_5FD3A0`, as explained above. The first 4-byte value is an address inside the procedure `sub_401170`, which points to this code:

```Assembly
.text:00401189                 pop     ebx
.text:0040118A                 ret
```

This code pops the fourth 4-byte value, and assigns the register `ebx` to that value. This is needed because the `ret` instruction jumps to a location where `ebx` is expected to be `NULL`.

The next values in the payload are `96 0B 5F 00  00 00 00 00`. The first value is an address inside the procedure `sub_5F0B30`, which points to this code:

```Assembly
.text:005F0B96                 mov     eax, DWORD PTR [0x858364]
.text:005F0B9B                 cmp     eax, ebx
.text:005F0B9D                 jz      0x5F0BBC
.text:005F0B9F                 push    eax
.text:005F0BA0                 call    ds:DestroyWindow
.text:005F0BA6                 cmp     BYTE PTR [0x858370], bl
.text:005F0BAC                 jnz     0x5F0BB6
.text:005F0BAE                 push    1
.text:005F0BB0                 call    ds:ShowCursor
.text:005F0BB6                 mov     DWORD PTR [0x858364], ebx
.text:005F0BBC                 pop     ebx
.text:005F0BBD                 ret
```

This is a more complicated code snippet, but in summary, it destroys the fullscreen window if it exists, and makes the cursor visible again if it was set invisible. Since the game's window is created before the assets files are loaded, it needs to be destroyed so that the message box isn't covered by it. At address `0x005F0BBC`, there is another `pop` instruction, so a value needs to be added before the next return address, which is the purpose of the second value in this part of the payload.

The next values in the payload are `2D CB 59 00  57 51 40 00  94 D2 86 00`. The first value is an address inside the procedure `sub_59CAF0`, which points to this code:

```Assembly
.text:0059CB2D                 pop     esi
.text:0059CB2E                 pop     edi
.text:0059CB2F                 ret
```

This pops the first value, an address to some code, into `esi` and the second value, an address to a global variable, into `edi`. This sets up the values needed for the next code section that gets run.

The next values in the payload are `2B CB 59 00  04 00 00 00  00 00 00 00`. The first value is an address that points to the instruction just before the last one.

```Assembly
.text:0059CB2B                 mov     [edi], esi
.text:0059CB2D                 pop     esi
.text:0059CB2E                 pop     edi
.text:0059CB2F                 ret
```

This sets the pointer at the address stored in `edi` to the address stored in `esi`. This sets up a jump instruction further down to prevent a crash. This also pops two values from the stack, so two more values are added to the payload here to account for that. The value in `esi` is set to 4 using the second value, as that value is needed later.

The next value in the payload is `15 5C 40 00`, which is an address inside the procedure `sub_405C00`, which points to this code:

```Assembly
.text:00405C15                 xor     eax, eax
.text:00405C17                 ret
```

This simply set the register `eax` to `NULL`. This is needed for the next part.

The last values in the payload are `00 85 61 00  40 00 04 00  F7 93 61 00  00 00 00 00`, followed by the string shown in the message box. The first value points inside the procedure `sub_6184A0` at these instructions:

```Assembly
.text:00618500                 push    eax
.text:00618501                 lea     ecx, [esp+0x10]
.text:00618505                 push    ecx
.text:00618506                 push    0
.text:00618508                 call    ds:MessageBoxA
.text:0061850E                 cmp     esi, 4
.text:00618511                 jnz     0x61851F
.text:00618513                 call    0x618480
                               ...
```

This creates the message box using the Win32 API function `MessageBoxA(HWND hWnd, LPCSTR lpText, LPCSTR lpCaption, UINT uType)`. The last argument, `uType`, is set in the payload using the second value. This sets the message box to have the question mark icon, as well as sets it to appear on top of other windows. The instructions set `hWnd` and `lpCaption` to `NULL`, which is the default value for these two arguments. The `lea` instruction sets `eax` to the address of the message string in the payload, and the `push` instruction sets it as the `lpText` argument.

The procedure `sub_6184A0` expects a stack size of at least 8196 bytes, but the stack is only 1056 bytes at this point, and it will crash if the procedure is left to continue normally. This is where the code using `esi` and `edi` before comes in. Since `esi` is 4, the procedure `sub_618480` gets called, which looks like this:

```Assembly
.text:00618480                 mov     eax, DWORD PTR [0x86D294]
.text:00618485                 test    eax, eax
.text:00618487                 jz      short 0x61848B
.text:00618489                 jmp     eax
```

The instruction at address `0x0059CB2B` executed earlier set the value at address `0x0086D294` to a non-null value, so the code jumps to the address stored there. The value was set to `0x00405157`, which points inside the procedure `sub_405050` at the following code:

```Assembly
.text:00405157                 pop     ecx
.text:00405158                 ret
```

The call instruction at `0x00618513` pushed another return address to the stack (overriding the second value), so this code first pops that value off the stack, then returns to the code pointed to by the third value. That value is an address inside the standard-library procedure `__crtExitProcess` (starting at address `0x006193CE`), which points to this code:

```Assembly
.text:006193F7                 call    ds:ExitProcess
.text:006193FD                 int     3
```

This code ends the process with the status code 0 from the fourth value. Since `ExitProcess` does not return execution to the caller, the interrupt following it is never executed, as the program has successfully terminated.

## Version Differences and Payload Compatibility

While the intention was to create a single payload that works on any version of the game, that goal was sadly not obtainable.

Most versions of the game use the same memory layout, so the same payload works with all of them. In particular, the original Retail version of the game, as well as the No-CD patches, all use the same memory layout, and so one payload can work with all of them in this way. It is unknown if a payload that relies on the stack pointer's address will work on all these variants, as the DRM runs code that may modify the stack, but all the No-CD versions tested all have the same stack pointer when loading any particular asset file.

The Steam release of the game appears to use a different memory layout from the other releases. It is difficult to analyze how exactly the release is different due to the DRM added through the Steam client, but analyzing the memory while the process was running did show that the code offsets were slightly changed. In particular, all of the code addresses above, **except for the first one**, was offset by `0x30`. Since the offsets weren't entirely consistent, it's likely that the Steam version was separately compiled (or at least separately linked) from the Retail version. This means it's infeasible to write a single payload that affects all variants of the game.
