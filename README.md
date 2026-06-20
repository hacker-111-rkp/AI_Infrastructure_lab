# AI_Infrastructure_lab
project_1
# AI Infrastructure Lab

## Overview

AI Infrastructure Lab is a simulations of a GPU cluster management system inspired by the resource scheduling challenges faced in large-scale AI and machine learning environments.

The project focuses on building core infrastructure components such as GPU scheduling, job management, queue handling, resource allocation, and memory-aware scheduling.

The goal is to understand and implement concepts commonly used in AI infrastructure platforms and distributed compute systems.

---

## Features

### GPU Resource Management

* GPU resource modeling
* Memory tracking
* GPU status monitoring
* Current job tracking

### Job Management

* Job submission
* Job lifecycle states

  * Waiting
  * Running
  * Completed
  * Failed
* Priority-based execution

### Queue System

* FIFO queue implementation
* Job enqueue and dequeue operations
* Queue monitoring

### Scheduler

* First-Come First-Serve (FCFS) scheduling
* Priority scheduling
* GPU allocation logic
* Memory-aware job placement

---

## Project Structure

```text
ai-infrastructure-lab/

├── docs/
│   ├── architecture.md
│   └── system_design.md
│
├── models/
│   ├── gpu.py
│   ├── job.py
│   └── queue.py
│
├── scheduler/
│   └── scheduler.py
│
├── main.py
└── README.md
```

---

## Architecture

```text
User Submission
       │
       ▼
   Job Queue
       │
       ▼
   Scheduler
       │
       ▼
 Resource Allocation
       │
       ▼
      GPUs
```

---

## Current Scheduler Workflow

```text
Job Submission
      │
      ▼
Added to Queue
      │
      ▼
Scheduler Selects Job
      │
      ▼
Find Available GPU
      │
      ▼
Assign Job
      │
      ▼
Update Resource Usage
```

---

## Example Output

```text
Job 2 (Priority 10) assigned to GPU 0
Job 3 (Priority 5) assigned to GPU 1
NO GPU available
```

---

## Technologies

* Python
* Object-Oriented Programming
* Data Structures
* Scheduling Algorithms
* Git
* GitHub

---

## Planned Features

* Job completion and GPU release
* Memory fragmentation analyzer
* Real-time monitoring dashboard
* Dockerized deployment
* Metrics collection
* Scheduling algorithm comparison
* REST API
* Web-based visualization

---

## Learning Objectives

* Resource scheduling
* Queue management
* GPU allocation strategies
* Infrastructure engineering concepts
* Systems design
* AI platform architecture

---

## Author

Rakshita Parikh

AI Infrastructure Lab is a personal systems engineering project focused on learning GPU resource management and AI infrastructure concepts.

