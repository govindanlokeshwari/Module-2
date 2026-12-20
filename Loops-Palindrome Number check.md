## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

<img width="482" height="391" alt="image" src="https://github.com/user-attachments/assets/a2a5fd8e-b0e5-4ac3-bed1-f089acc2a9c0" />

## Output
<img width="308" height="90" alt="image" src="https://github.com/user-attachments/assets/17d706cb-106c-4f61-a5fb-cee6385739ca" />

## Result
A Python program was written using a while loop to reverse the digits of num (stored in temp) into rev using rev = (10 * rev) + temp % 10 and temp = temp // 10, then compared rev with num to determine that 121 is a palindrome.
