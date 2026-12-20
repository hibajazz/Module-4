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
    if not line.startswith('T'):
        count += 1

file.close()
print("Number of lines not starting with 'T':", count)

```

## Output
<img width="1028" height="779" alt="Screenshot 2026-12-20 204348" src="https://github.com/user-attachments/assets/1036f0c2-035c-4a70-8101-38b6eb16ad04" />

<img width="837" height="168" alt="Screenshot 2026-12-20 204512" src="https://github.com/user-attachments/assets/8fe6495f-6d29-4993-8571-889696d99629" />





## Result
Thus, the Python program to count the number of lines in story.txt that do not start with the letter 'T' was successfully executed, and the output was verified.
