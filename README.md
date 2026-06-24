# String Slicing in C

This program demonstrates how to extract a part of a string using a function.

The function takes:

- A string
- Starting index (`a`)
- Ending index (`b`)

It inserts a null character (`'\0'`) at the ending index, which marks the end of the sliced string. Then it returns the address of the starting index.

For example, when slicing `"Ayush Ojha"` from index `1` to index `4`, the output is:

```text
yus
