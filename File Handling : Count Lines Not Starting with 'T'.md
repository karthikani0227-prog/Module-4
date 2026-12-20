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
count = 0

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count += 1

f.close()

print(count)
```

## Output
<img width="192" height="132" alt="image" src="https://github.com/user-attachments/assets/247ade5e-d91c-4232-ad61-c96033c4168f" /><br>
<img width="71" height="46" alt="image" src="https://github.com/user-attachments/assets/780a38c8-4724-45b1-9515-eb1de22c70b9" />

## Result


Thus, the Python program to count the number of lines that do not start with the letter 'T' in a text file was executed successfully.


