Assignment 1 — Recursion
Algorithms and Data Structures · Python 3

Each script reads input from the keyboard and prints the result and the number of recursive calls, including base cases. Task 5 is a manual trace in the report.
Run a task
If you downloaded GitHub_2412_CHAT.zip, extract it first. In the folder containing the Python files, run:
python3 task1.py
Enter 2412 10 and press Enter. The output is:
9
Calls: 4
Sample inputs
File	Problem	Input	Result
task1.py	Sum of digits in base b	2412 2	6
task2.py	Array maximum	6 then 3 -7 12 5 12 0 on the next line	12
task3.py	Modular powers	3 2412 1000	Both methods return 441. The linear method takes 2,413 calls and the fast method takes 13.
task4.py	Sequence with two starting values	0 1 20	6765
task6.py	Tower of Hanoi	4	15 moves
task7.py	Grid paths, variant 2	3 7	28 paths
The scripts assume valid integer inputs. Use a base of at least 2, a nonempty array, a positive modulus and positive grid dimensions. Use nonnegative values for the number in Task 1, exponents, sequence indices and disk counts. Large inputs may exceed Python's recursion limit or take a long time.
