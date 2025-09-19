## Automatic Line Breaks (python)

*By Enchantingnova*

This script will take a file and insert line breaks after semicolons so that code becomes somewhat more readable
```python
import sys

if len(sys.argv) > 1:
    fileName = sys.argv[1]
else:
    fileName = input("What file to read?")

outputFile = open("output.js", "w")
outputFile.write("")
outputFile.close()

outputFile = open("output.js", "a")
file = open(fileName, "r")

for char in file.readline():
    outputFile.write(char)
    if char == ";":
        outputFile.write("\n")

file.close()
outputFile.close()
```
