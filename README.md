🏦 Bank Queue Management System (Java)

A simple yet functional Bank Queue Simulation System implemented in Java.
It models a queue of customers waiting for transactions like deposits and withdrawals, using an array-based circular queue.
Users can add customers, process them in order, and print the full queue with totals for all transactions.

✨ Features

Queue-based design using arrays with wraparound indexing

Add customers to the queue (name, transaction type, amount)

Process the next person in line (FIFO order)

View all queued customers with running totals for deposits and withdrawals

Prevents overflow and underflow (queue full or empty)

Simple console-driven menu system

🧠 Concepts Demonstrated

Data Structures: Circular Queue (Array-based)
OOP Principles: Encapsulation
User Interaction: Console-based input/output
Data validation and control flow
Transaction tracking and aggregation

🧩 Class Overview
BankQueue
Method	Description
addToQueue(String name, int type, double amount)	Adds a customer to the queue
processNext()	Processes and removes the next customer in line
printQueue()	Displays all customers with transaction totals
isEmpty()	Checks if the queue is empty
isFull()	Checks if the queue is full
