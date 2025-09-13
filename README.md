# Evasion
## Objective

This program encrypts a specified binary file, modifies its content to evade basic signature-based detection methods, and restores it after a set time delay. The encryption is reversible, allowing the original binary to be decrypted and executed after a specific delay.
## How Anti-Virus (AV) Software Detects Viruses

Anti-virus software often detects malicious files by analyzing binary patterns or "signatures" within the code.

When a binary matches a known signature or exhibits certain behavioral patterns, it is flagged as a potential threat. AVs also utilize heuristic analysis to detect unusual changes to known binaries or suspicious file behaviors.
## How This Program Bypasses Anti-Virus Detection

The program modifies the binary's signature by encrypting each byte using a simple obfuscation algorithm. This process changes the byte patterns within the binary, altering its signature enough to potentially bypass simple signature-based detection. By adding a configurable padding size, it also changes the binary's overall structure, making detection more difficult. After a configurable evasion period, the program decrypts the file back to its original state.
## How the Program Works

    Encryption: The program reads each byte of the specified binary file and applies an incremental encryption algorithm. It then increases the file size by a specified amount (padding).
    Evasion Delay: The program waits a specified number of seconds before restoring the binary to its original state.
    Decryption and Execution: After the delay, the program decrypts the file, removes the added padding, and then executes the original binary.

## Showcase

   (video here)[https://youtu.be/QNhqhUVdLSg]

## Usage Instructions

    Place the executable you want to encrypt in the same directory as this script.
    Run the script from the command line:

I used calc.exe from C:\Windows\System32\calc.exe

   python evasion.py calc.exe