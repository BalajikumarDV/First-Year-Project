Elevator System Simulation using Stack in C

A simple Elevator System Simulation developed in C language using the Stack Data Structure.
This project demonstrates how an elevator handles passenger floor requests and simulates elevator movement in upward and downward directions.

📌 Project Overview

This project simulates the basic working of an elevator system where:

Users enter the elevator
Select their destination floors
Elevator moves either Up or Down
Passengers exit at their selected floors

The project uses a Stack (LIFO) approach to manage floor requests.

🎯 Aim

To simulate the operation of an elevator system and demonstrate the implementation of a Stack Data Structure in C programming.

🚀 Features
Elevator movement simulation (Up / Down)
Stack implementation using arrays
Push and Pop operations
User-friendly console interaction
Handles multiple passengers
Displays floor-wise passenger exit details
Simple and beginner-friendly project
🛠 Technologies Used
Programming Language: C
Compiler: Turbo C / GCC
Concepts Used:
Stack Data Structure
Arrays
Functions
Conditional Statements
Loops
📂 Project Structure
Elevator-System/
│── elevator.c
│── README.md
⚙️ Software Requirements
Turbo C++
GCC Compiler
Code::Blocks / Dev C++ / VS Code
💻 Hardware Requirements
Intel Core i5 Processor or higher
4GB+ RAM
Windows/Linux/macOS
📖 How It Works
User selects elevator direction:
Up
Down
User enters:
Number of persons
Desired floors
Floors are stored in a stack.
Elevator processes floor requests and displays:
Current floor
Number of persons exiting
📸 Sample Output
Elevator
1) Up
2) Down
Enter your choice: 1

Enter number of persons enter into elevator:
3

Choose floor(s):
1   2
3   4
5   6

1 person: 2
2 person: 5
3 person: 6

Going Up

In 6 floor 3 person(s) exit
In 5 floor 2 person(s) exit
In 2 floor 1 person(s) exit
🧠 Data Structure Used
Stack (LIFO)

The elevator uses a Stack where:

push() → Adds floor requests
pop() → Removes processed floor requests

This demonstrates the Last In First Out concept.

📋 Functions Used
Function	Description
init()	Initializes stack
isFull()	Checks stack overflow
isEmpty()	Checks stack underflow
push()	Adds floor into stack
pop()	Removes floor from stack
🔍 Program Explanation

The program:

Creates an elevator stack
Accepts passenger floor requests
Simulates elevator movement
Pops floor requests one by one
Displays passenger exit information

It also handles:

Stack Overflow
Stack Underflow
Invalid user choices
📈 Future Enhancements
Multiple elevator support
GUI-based elevator simulation
Better scheduling algorithms (FIFO, Priority)
Real-time floor tracking
Dynamic floor limits
Voice-enabled commands
Error validation for invalid floor input
▶️ Running Procedure
Using GCC
gcc elevator.c -o elevator
./elevator
Using Turbo C++
Open Turbo C++
Create a new C file
Paste the source code
Compile and Run
📚 Learning Outcomes

Through this project, you can learn:

Stack Data Structure implementation
Function handling in C
Console-based simulation
Problem-solving using C programming
Real-world application of stacks
🤝 Contribution

Contributions, suggestions, and improvements are welcome.

Fork the repository
Create a new branch
Commit changes
Open a Pull Request
📄 License

This project is open-source and available under the MIT License.

👨‍💻 Author

Balaji Kumar DV

GitHub: BalajikumarDV GitHub
LinkedIn: Balaji Kumar DV LinkedIn
