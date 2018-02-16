## Synopsis

It's been discovered that a buffer overflow can be caused in Midnight Club 2 by a modified DAT file, which can lead to code injection. By replacing the DAT file with a Zip archive where one of the files' name, extra data, or comment is larger than 256 bytes, the game will overflow the buffer allocated for those fields. Since the buffers are on the stack, this overflow can override other data on the stack, including return addresses. Since most versions of Midnight Club 2 do not make use of Address Space Layout Randomization, the return addresses can be replaced with known values to execute arbitrary code.

## Example

Below is an example of a file that can trigger this exploit. It produces a custom pop-up message, and safely closes the game. The file is a completely valid Zip file, and you can even open it and read the file inside. Backup the original `assets_p.dat` file, and move the sample into the same folder as `mc2.exe`.

If you are using the Steam version: [assets_p.dat](files/steam/assets_p.dat)

For all other versions: [assets_p.dat](files/general/assets_p.dat)

## Impact

If you only play Midnight Club 2 unmodified, then this issue shouldn't affect you. This exploit requires modifying the game's files, so it won't affect you if you keep the game's original data files.

However, the existence of this exploit means you can't trust mods that replace any of the game's .dat files (including `assets_p.dat` and `streams_pc.dat`). Unless you can completely trust the source of the mod, you should be weary of any replacement .dat files in a mod download. Since the files are entirely valid Zip files, it's unlikely that any antivirus or antimalware software can (or ever will) be able to recognize it as malware. A tool has been developed called the [MC2 Asset Archive Checker](https://github.com/LRFLEW) that can analyze any asset file and check for any buffer overflows. It is recommended that you run the tool on any asset files where you cannot completely trust the source of the file.

[OpenMC2](https://github.com/LRFLEW/OpenMC2) (an open-source rewrite of the Midnight Club 2 engine) enabled DEP and ASLR in [@8e6277b](https://github.com/LRFLEW/OpenMC2/commit/8e6277b9d0fc8a63f4784b4ad593b0f04a533fc0), and fixed the buffer overflows in [@6a79ab5](https://github.com/LRFLEW/OpenMC2/commit/6a79ab52a41dd317ed042e9adb71df951ad67b5c). Both these changes will be included in the upcoming v0.0.2 release.

## Explanation

The buffer overflow occurs in the function that loads the list of files stored in a DAT file (VA `0x005FD3A0` for non-Steam executables). This function loads the metadata for the files in the archive, including filename, size, and offset inside the archive file. The function branches into two parts: one that handles the "Optimized Archives" that the game comes with, and the other that processes Zip files. The handling of optimized archives loads the data with little processing, but Zip files requires parsing the headers for the metadata.

Zip files have three types of headers: local header, central directory header, and end header. Each header has a fixed size part, followed by 2, 3, or 1 variable-length fields respectively. The local headers are never read by Midnight Club 2, and the game won't recognize the file as a Zip archive if the variable length field in the end header (the archive comment) isn't empty. The only variable length fields the game processes are the three in the central directory headers: the file name, the extra data (usually platform-specific data), and a file comment.

Each of these three fields can be up to 65535 bytes each according to the Zip file format. However, Midnight Club 2 only allocates 256 bytes for reading each of these fields, and **doesn't perform any checks on the size of the fields**. The game's original source code looked something like this:

```C++
uint16_t nameLen, extraLen, commentLen;
char name[256], extra[256], comment[256];

...

file->read(&nameLen, 2);
file->read(&extraLen, 2);
file->read(&commentLen, 2);
...
file->read(name, nameLen);
name[nameLen++ & 0xFF] = '\0';
file->read(extra, extraLen);
file->read(comment, commentLen);

...

```

The function reserves these arrays on the stack. The stack holds function-local data, including the return address that lets the function know how to return to the function that called it. This function reserves 868 bytes when it is called. The first 256 bytes are for `comment[]`, the next 256 bytes are for `extra[]`, and the next 256 bytes are for `name[]`, with the remaining 100 bytes used for other variables. Remember that the stack reserves new memory in lower addresses than older stack memory. Inside the function, the stack looks like this:

![A diagram of the stack, showing left to right: unreserved space, saved registers, local variables, name buffer, extra buffer, comment buffer, return address, and previous functions' stack data.](/images/stack.png)

When these fields' length is larger than the allocated area, they overflow into other memory. The name field first overflows into the extra buffer, and the extra field first overflows into the comment buffer. When the comment buffer overflows, the first value it overrides is the return address for the current function. If the value is overwritten with a random value, the game will most likely crash. However, if the address is replaced with the address of valid code, it will jump to that location and execute the code.

Address Space Layout Randomization (ASLR) would make it impractical to use this exploit. ASLR randomizes the addresses for the loaded code and data, so you wouldn't be able to reliably replace the return address with a usable value. The game appears to have been originally compiled in a way that allows it to make use of ASLR, as it has the relocations table necessary to make it work. However, ASLR was first implemented in Windows Vista, and the [Windows Vista compatibility patch](http://www.nicolaspeople.com/ch3rokeesblog/?p=33) ends up disabling it. It's not likely ASLR can be used on most versions of the executable, as the relocations table may not have been updated for modifications made, such as adding (or patching out) DRM.

In addition, the Windows Vista patch also disables Data Execution Protection (DEP). DEP prevents certain operations on regions of memory. In particular, DEP prevents executing code from areas intended for data, including the stack. Since DEP is disabled, the overwritten return address can point to the stack, allowing an attacker to execute binary instructions loaded from the file. This means that this exploit can be used to execute any code the attacker desires. Similar to ASLR, it appears that the original executable supported DEP, but modifications made to the executable (including adding DRM) broke DEP support.

## Attribution.

This exploit was discovered by [@LRFLEW](https://github.com/LRFLEW). The [MC2 Overflow Checker](https://github.com/LRFLEW) was written by [@LRFLEW](https://github.com/LRFLEW) and [@Krutonium](https://github.com/Krutonium).
