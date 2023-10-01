There is an _obfuscator.sh_ script in the _scripts/obfuscator_ folder. 

The script is aimed to obfuscate passed as an argument string. The passed string converts to a string consisting of UInt8 numbers separated by a space. Each number represents a byte that was obtained by performing an XOR operation between the byte representation of the obfuscated string and the byte representation of the salt string.

SCRIPT USAGE:
`./obfuscator.sh <string_to_obfuscate>`

The entire sequence of actions looks like this:

- Add a file with name `salt` into the folder with the `obfuscator.sh`.
- Insert a salt string into that file (to get the salt string, ask a team member).
- Run the `obfuscator.sh` script with the original API key as an argument (to get the API key, ask a team member).
- As a result, you will get a file `api-key` with the obfuscated key in the same folder as the script.
