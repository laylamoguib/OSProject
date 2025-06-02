# Multi-Core Execution System with Master-Slave Architecture

## Project Overview

This project implements a **multi-core execution system** using a **master-slave architecture**. The system enables concurrent execution of tasks across multiple cores, ensuring efficient resource utilization and task management. The master core coordinates the execution and delegates tasks to slave cores, which process tasks concurrently. The project is implemented in **Java** and focuses on concepts like shared memory, process scheduling, and execution monitoring.

---

## Features

1. **Master-Slave Architecture**:
   - Master core schedules and delegates tasks.
   - Two slave cores execute tasks concurrently.

2. **Shared Memory**:
   - Centralized shared memory for storing variables and data.
   - Ensures data consistency across cores.

3. **Scheduling Algorithms**:
   - **Round Robin (RR)**: Allocates time slices (quantum = 2) to processes in rotation.
   - **Shortest Job First (SJF)**: Prioritizes processes with fewer instructions.

4. **Process Control Block (PCB)**:
   - Maintains process metadata, including Process ID, Program Counter, and Memory Boundaries.

5. **Instruction Handling**:
   - Supports variable assignments, arithmetic operations, and print commands.

6. **Execution Monitoring**:
   - Tracks and displays the status of processes on each core at every clock cycle.
   - Logs process completion and updates system status in real-time.

---

## System Components

1. **Ready Queue**:
   - Manages processes waiting for execution.
   - Allows the master core to assign tasks to slave cores.

2. **Memory**:
   - Shared memory for storing and accessing variables and data.

3. **Process Control Block (PCB)**:
   - Tracks essential process information like:
     - Process ID
     - Program Counter
     - Memory Boundaries

4. **Scheduling Algorithms**:
   - **Round Robin**: Time-based rotation of processes.
   - **Shortest Job First**: Executes the shortest process first.

5. **Operations**:
   - **Variable Assignment**: Assign values to variables.
   - **Arithmetic Operations**: Perform addition, subtraction, multiplication, and division.
   - **Print Commands**: Output results in a thread-safe manner.

---

## Implementation Instructions

### 1. Initialize Queues and Memory
- Set up the **Ready Queue** to manage processes.
- Create a **shared memory management system** for storing variables and program data.

### 2. Parsing Programs
- Read input files containing instructions.
- Parse and classify instructions into:
  - Variable Assignments
  - Arithmetic Operations
  - Print Commands

### 3. Implement Operations
- **Variable Assignment**: Assign values to variables (direct values or via user input).
- **Arithmetic Operations**: Perform addition, subtraction, multiplication, and division.

### 4. Implement Scheduling Algorithms
- **Round Robin**: Allocate quantum of 2 to each process in rotation.

### 5. Execution Control
- Iterate through parsed instructions.
- Delegate tasks to slave cores based on the selected scheduling algorithm.
- Monitor and log process execution and completion.

### 6. Testing and Debugging
- Test with various input scenarios, including edge cases.
- Debug and resolve any issues to ensure smooth execution.

---

## Expected Outputs

At every clock cycle, the following outputs are displayed:

1. **Ready Queue**:
   - Shows the processes waiting for execution.

2. **Processor Status**:
   - Displays the current process executing on each core.

3. **Memory State**:
   - Lists variables and their values after each operation.

---

## Evaluation Criteria

1. **Correctness**:
   - All operations (assignments, arithmetic, print) function correctly.
   - Variables hold correct values after execution.

2. **Scheduling Algorithms**:
   - Round Robin rotates processes correctly.

3. **Execution Monitoring**:
   - Accurate display of currently executing processes.
   - Correct tracking of process completion.

4. **Error Handling**:
   - Handles unexpected inputs gracefully.
   - Robust against edge cases.

5. **Debugging**:
   - Free from logical errors.
   - Runs smoothly under various scenarios.

---

