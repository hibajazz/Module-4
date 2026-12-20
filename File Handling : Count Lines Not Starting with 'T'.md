# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
file = open("story.txt", "r")
count = 0

for line in file:
    line = line.strip()
    if line and not line.startswith('T'):
        count += 1

file.close()
print("Number of lines not starting with 'T':", count)

```

## Output
<img width="1107" height="772" alt="{B513C71C-C487-48BA-AE02-83DCADB87CCE}" src="https://github.com/user-attachments/assets/693b2ed5-65c0-4728-be61-d796430e54ec" />

<img width="827" height="201" alt="{79E7E4D3-C4C0-4924-9C3C-0A73A8DE4D41}" src="https://github.com/user-attachments/assets/fdb2efd0-4716-4715-b91f-5a163f7c8f1b" />






## Result
Thus, the Python program to count the number of lines in story.txt that do not start with the letter 'T' was successfully executed, and the output was verified.
