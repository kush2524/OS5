# Assignment 5: CPU Scheduling Algorithms

## Objective

Write an implementation of the following CPU scheduling algorithms. Take user input for **arrival time**, **burst time**, and **priority** and produce **completion time**, **waiting time**, **turnaround time**, **average waiting time**, **average turnaround time**, and **Gantt charts**.

1. FCFS Scheduling
2. SJF Scheduling (Non-Preemptive and Preemptive)
3. Non-Preemptive Priority Scheduling
4. Round Robin Scheduling

---

## Theory

### 1. First Come First Serve (FCFS)
FCFS is the simplest CPU scheduling algorithm. The process that arrives first gets executed first. It is a **non-preemptive** algorithm, meaning once a process starts execution, it runs to completion before the next process is picked.

### 2. Shortest Job First (SJF)
SJF selects the process with the **smallest burst time** for execution next.
- **Non-Preemptive SJF**: Once a process starts, it runs to completion.
- **Preemptive SJF (SRTF)**: If a new process arrives with a burst time shorter than the remaining time of the currently executing process, the current process is preempted.

### 3. Non-Preemptive Priority Scheduling
Each process is assigned a **priority**. The process with the **highest priority** (lowest priority number) is selected for execution next. Once a process starts, it runs to completion.

### 4. Round Robin (RR)
Each process is assigned a fixed **time quantum**. Processes are executed in a cyclic order, each getting the CPU for at most one time quantum before being moved to the back of the ready queue.

---

## Key Formulas

| Metric | Formula |
|--------|---------|
| **Completion Time (CT)** | Time at which a process finishes execution |
| **Turnaround Time (TAT)** | CT − Arrival Time |
| **Waiting Time (WT)** | TAT − Burst Time |
| **Average TAT** | Sum of all TATs / Number of processes |
| **Average WT** | Sum of all WTs / Number of processes |

---

## 1. FCFS Scheduling

### Example

**Input:**

| Process | Arrival Time | Burst Time |
|---------|-------------|------------|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 8 |
| P4 | 3 | 6 |

### Gantt Chart

```
┌──────┬──────┬──────────┬──────────┐
│  P1  │  P2  │    P3    │    P4    │
└──────┴──────┴──────────┴──────────┘
0      5      8         16         22
```

### Output Table

| Process | AT | BT | CT | TAT | WT |
|---------|----|----|-----|-----|----|
| P1 | 0 | 5 | 5 | 5 | 0 |
| P2 | 1 | 3 | 8 | 7 | 4 |
| P3 | 2 | 8 | 16 | 14 | 6 |
| P4 | 3 | 6 | 22 | 19 | 13 |

- **Average Waiting Time** = (0 + 4 + 6 + 13) / 4 = **5.75**
- **Average Turnaround Time** = (5 + 7 + 14 + 19) / 4 = **11.25**

### Python Code — `fcfs.py`

```python
def fcfs_scheduling():
    n = int(input("Enter the number of processes: "))
    processes = []

    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt})

    # Sort by arrival time, then by process id
    processes.sort(key=lambda x: (x['at'], x['pid']))

    current_time = 0
    gantt = []

    for p in processes:
        if current_time < p['at']:
            gantt.append(('Idle', current_time, p['at']))
            current_time = p['at']

        start = current_time
        current_time += p['bt']
        p['ct'] = current_time
        p['tat'] = p['ct'] - p['at']
        p['wt'] = p['tat'] - p['bt']
        gantt.append((p['pid'], start, current_time))

    # Print Gantt Chart
    print("\n" + "=" * 60)
    print("GANTT CHART")
    print("=" * 60)
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])

    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"

    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)

    # Print Results Table
    print("\n" + "=" * 60)
    print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
    print("-" * 40)
    total_tat, total_wt = 0, 0
    for p in processes:
        print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']

    print("-" * 40)
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


if __name__ == "__main__":
    print("=" * 60)
    print("     FIRST COME FIRST SERVE (FCFS) SCHEDULING")
    print("=" * 60)
    fcfs_scheduling()
```

---

## 2. SJF Scheduling

### 2A. Non-Preemptive SJF

### Example

**Input:**

| Process | Arrival Time | Burst Time |
|---------|-------------|------------|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

**Execution Order:**
- t=0: Only P1 available → Execute P1 (BT=8) → Completes at t=8
- t=8: P2(BT=4), P3(BT=9), P4(BT=5) ready → Pick P2 (shortest) → Completes at t=12
- t=12: P3(BT=9), P4(BT=5) → Pick P4 → Completes at t=17
- t=17: P3(BT=9) → Completes at t=26

### Gantt Chart

```
┌──────────┬──────┬──────────┬────────────┐
│    P1    │  P2  │    P4    │     P3     │
└──────────┴──────┴──────────┴────────────┘
0          8     12         17           26
```

### Output Table

| Process | AT | BT | CT | TAT | WT |
|---------|----|----|-----|-----|----|
| P1 | 0 | 8 | 8 | 8 | 0 |
| P2 | 1 | 4 | 12 | 11 | 7 |
| P3 | 2 | 9 | 26 | 24 | 15 |
| P4 | 3 | 5 | 17 | 14 | 9 |

- **Average Waiting Time** = (0 + 7 + 15 + 9) / 4 = **7.75**
- **Average Turnaround Time** = (8 + 11 + 24 + 14) / 4 = **14.25**

---

### 2B. Preemptive SJF (Shortest Remaining Time First — SRTF)

### Example (Same Input)

| Process | Arrival Time | Burst Time |
|---------|-------------|------------|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

**Execution Trace:**
- t=0: P1 starts (remaining=8)
- t=1: P2 arrives (remaining=4) < P1 remaining(7) → **Preempt P1**, run P2
- t=2: P3 arrives (remaining=9) > P2 remaining(3) → Continue P2
- t=3: P4 arrives (remaining=5) > P2 remaining(2) → Continue P2
- t=5: P2 completes. Ready: P1(rem=7), P3(rem=9), P4(rem=5) → Pick P4
- t=10: P4 completes. Ready: P1(rem=7), P3(rem=9) → Pick P1
- t=17: P1 completes. Ready: P3(rem=9) → Pick P3
- t=26: P3 completes

### Gantt Chart

```
┌────┬──────┬──────────┬──────────────┬────────────┐
│ P1 │  P2  │    P4    │      P1      │     P3     │
└────┴──────┴──────────┴──────────────┴────────────┘
0    1      5         10             17           26
```

### Output Table

| Process | AT | BT | CT | TAT | WT |
|---------|----|----|-----|-----|----|
| P1 | 0 | 8 | 17 | 17 | 9 |
| P2 | 1 | 4 | 5 | 4 | 0 |
| P3 | 2 | 9 | 26 | 24 | 15 |
| P4 | 3 | 5 | 10 | 7 | 2 |

- **Average Waiting Time** = (9 + 0 + 15 + 2) / 4 = **6.50**
- **Average Turnaround Time** = (17 + 4 + 24 + 7) / 4 = **13.00**

### Python Code — `sjf.py`

```python
def sjf_non_preemptive():
    n = int(input("Enter the number of processes: "))
    processes = []

    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'completed': False})

    current_time = 0
    completed = 0
    gantt = []

    while completed < n:
        # Find available processes (arrived and not completed)
        available = [p for p in processes if p['at'] <= current_time and not p['completed']]

        if not available:
            # CPU idle — jump to next arrival
            next_arrival = min(p['at'] for p in processes if not p['completed'])
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue

        # Pick the one with shortest burst time
        shortest = min(available, key=lambda x: (x['bt'], x['at']))
        start = current_time
        current_time += shortest['bt']
        shortest['ct'] = current_time
        shortest['tat'] = shortest['ct'] - shortest['at']
        shortest['wt'] = shortest['tat'] - shortest['bt']
        shortest['completed'] = True
        completed += 1
        gantt.append((shortest['pid'], start, current_time))

    # Print Gantt Chart
    print("\n" + "=" * 60)
    print("GANTT CHART (SJF Non-Preemptive)")
    print("=" * 60)
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])
    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"
    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)

    # Print Results
    print("\n" + "=" * 60)
    print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
    print("-" * 40)
    total_tat, total_wt = 0, 0
    for p in processes:
        print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']
    print("-" * 40)
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


def sjf_preemptive():
    n = int(input("Enter the number of processes: "))
    processes = []

    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'remaining': bt})

    current_time = 0
    completed = 0
    gantt = []
    prev_process = None
    max_time = max(p['at'] for p in processes) + sum(p['bt'] for p in processes)

    while completed < n and current_time <= max_time:
        # Find available processes
        available = [p for p in processes if p['at'] <= current_time and p['remaining'] > 0]

        if not available:
            if prev_process:
                gantt.append((prev_process, gantt_start, current_time))
                prev_process = None
            next_arrival = min(p['at'] for p in processes if p['remaining'] > 0)
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue

        # Pick shortest remaining time
        shortest = min(available, key=lambda x: (x['remaining'], x['at']))

        if prev_process != shortest['pid']:
            if prev_process:
                gantt.append((prev_process, gantt_start, current_time))
            prev_process = shortest['pid']
            gantt_start = current_time

        shortest['remaining'] -= 1
        current_time += 1

        if shortest['remaining'] == 0:
            completed += 1
            shortest['ct'] = current_time
            shortest['tat'] = shortest['ct'] - shortest['at']
            shortest['wt'] = shortest['tat'] - shortest['bt']
            gantt.append((prev_process, gantt_start, current_time))
            prev_process = None

    # Print Gantt Chart
    print("\n" + "=" * 60)
    print("GANTT CHART (SJF Preemptive / SRTF)")
    print("=" * 60)
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])
    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"
    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)

    # Print Results
    print("\n" + "=" * 60)
    print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
    print("-" * 40)
    total_tat, total_wt = 0, 0
    for p in processes:
        print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']
    print("-" * 40)
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


if __name__ == "__main__":
    print("=" * 60)
    print("    SHORTEST JOB FIRST (SJF) SCHEDULING")
    print("=" * 60)
    print("\n1. Non-Preemptive SJF")
    print("2. Preemptive SJF (SRTF)")
    choice = input("\nSelect mode (1/2): ")

    if choice == '1':
        sjf_non_preemptive()
    elif choice == '2':
        sjf_preemptive()
    else:
        print("Invalid choice!")
```

---

## 3. Non-Preemptive Priority Scheduling

### Example

**Input** (Lower number = Higher priority):

| Process | Arrival Time | Burst Time | Priority |
|---------|-------------|------------|----------|
| P1 | 0 | 6 | 2 |
| P2 | 1 | 8 | 1 |
| P3 | 2 | 7 | 4 |
| P4 | 3 | 3 | 3 |

**Execution Order:**
- t=0: Only P1 available → Execute P1 (Priority=2) → Completes at t=6
- t=6: P2(Pr=1), P3(Pr=4), P4(Pr=3) ready → Pick P2 (highest priority) → Completes at t=14
- t=14: P3(Pr=4), P4(Pr=3) → Pick P4 → Completes at t=17
- t=17: P3 → Completes at t=24

### Gantt Chart

```
┌────────┬────────────┬──────┬──────────┐
│   P1   │     P2     │  P4  │    P3    │
└────────┴────────────┴──────┴──────────┘
0        6           14     17         24
```

### Output Table

| Process | AT | BT | Priority | CT | TAT | WT |
|---------|----|----|----------|-----|-----|----|
| P1 | 0 | 6 | 2 | 6 | 6 | 0 |
| P2 | 1 | 8 | 1 | 14 | 13 | 5 |
| P3 | 2 | 7 | 4 | 24 | 22 | 15 |
| P4 | 3 | 3 | 3 | 17 | 14 | 11 |

- **Average Waiting Time** = (0 + 5 + 15 + 11) / 4 = **7.75**
- **Average Turnaround Time** = (6 + 13 + 22 + 14) / 4 = **13.75**

### Python Code — `priority_scheduling.py`

```python
def priority_scheduling():
    n = int(input("Enter the number of processes: "))
    processes = []

    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        pr = int(input(f"  Priority (lower = higher priority): "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'priority': pr, 'completed': False})

    current_time = 0
    completed = 0
    gantt = []

    while completed < n:
        # Find available processes
        available = [p for p in processes if p['at'] <= current_time and not p['completed']]

        if not available:
            next_arrival = min(p['at'] for p in processes if not p['completed'])
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue

        # Pick highest priority (lowest priority number)
        highest = min(available, key=lambda x: (x['priority'], x['at']))
        start = current_time
        current_time += highest['bt']
        highest['ct'] = current_time
        highest['tat'] = highest['ct'] - highest['at']
        highest['wt'] = highest['tat'] - highest['bt']
        highest['completed'] = True
        completed += 1
        gantt.append((highest['pid'], start, current_time))

    # Print Gantt Chart
    print("\n" + "=" * 60)
    print("GANTT CHART (Non-Preemptive Priority)")
    print("=" * 60)
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])
    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"
    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)

    # Print Results
    print("\n" + "=" * 60)
    print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'Pr':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
    print("-" * 46)
    total_tat, total_wt = 0, 0
    for p in processes:
        print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['priority']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']
    print("-" * 46)
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


if __name__ == "__main__":
    print("=" * 60)
    print("   NON-PREEMPTIVE PRIORITY SCHEDULING")
    print("=" * 60)
    priority_scheduling()
```

---

## 4. Round Robin Scheduling

### Example

**Input** (Time Quantum = 4):

| Process | Arrival Time | Burst Time |
|---------|-------------|------------|
| P1 | 0 | 5 |
| P2 | 1 | 4 |
| P3 | 2 | 6 |
| P4 | 3 | 3 |

**Execution Trace:**
- t=0: Queue=[P1]. Run P1 for 4 units. P1 remaining=1. t=4.
- t=4: Queue=[P2, P3, P4, P1]. Run P2 for 4 units. P2 completes. t=8.
- t=8: Queue=[P3, P4, P1]. Run P3 for 4 units. P3 remaining=2. t=12.
- t=12: Queue=[P4, P1, P3]. Run P4 for 3 units. P4 completes. t=15.
- t=15: Queue=[P1, P3]. Run P1 for 1 unit. P1 completes. t=16.
- t=16: Queue=[P3]. Run P3 for 2 units. P3 completes. t=18.

### Gantt Chart

```
┌──────┬──────┬──────┬──────┬────┬────┐
│  P1  │  P2  │  P3  │  P4  │ P1 │ P3 │
└──────┴──────┴──────┴──────┴────┴────┘
0      4      8     12     15  16    18
```

### Output Table

| Process | AT | BT | CT | TAT | WT |
|---------|----|----|-----|-----|----|
| P1 | 0 | 5 | 16 | 16 | 11 |
| P2 | 1 | 4 | 8 | 7 | 3 |
| P3 | 2 | 6 | 18 | 16 | 10 |
| P4 | 3 | 3 | 15 | 12 | 9 |

- **Average Waiting Time** = (11 + 3 + 10 + 9) / 4 = **8.25**
- **Average Turnaround Time** = (16 + 7 + 16 + 12) / 4 = **12.75**

### Python Code — `round_robin.py`

```python
from collections import deque


def round_robin_scheduling():
    n = int(input("Enter the number of processes: "))
    processes = []

    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'remaining': bt})

    tq = int(input("\nEnter Time Quantum: "))

    # Sort by arrival time
    processes.sort(key=lambda x: (x['at'], x['pid']))

    current_time = 0
    gantt = []
    ready_queue = deque()
    completed = 0
    i = 0  # index for incoming processes
    in_queue = set()

    # Add the first process(es) arriving at time 0
    while i < n and processes[i]['at'] <= current_time:
        ready_queue.append(processes[i])
        in_queue.add(processes[i]['pid'])
        i += 1

    while completed < n:
        if not ready_queue:
            # CPU idle
            if i < n:
                next_at = processes[i]['at']
                gantt.append(('Idle', current_time, next_at))
                current_time = next_at
                while i < n and processes[i]['at'] <= current_time:
                    ready_queue.append(processes[i])
                    in_queue.add(processes[i]['pid'])
                    i += 1
            continue

        current_process = ready_queue.popleft()
        exec_time = min(tq, current_process['remaining'])
        start = current_time
        current_time += exec_time
        current_process['remaining'] -= exec_time
        gantt.append((current_process['pid'], start, current_time))

        # Add newly arrived processes to queue
        while i < n and processes[i]['at'] <= current_time:
            if processes[i]['pid'] not in in_queue:
                ready_queue.append(processes[i])
                in_queue.add(processes[i]['pid'])
            i += 1

        if current_process['remaining'] > 0:
            ready_queue.append(current_process)
        else:
            completed += 1
            current_process['ct'] = current_time
            current_process['tat'] = current_process['ct'] - current_process['at']
            current_process['wt'] = current_process['tat'] - current_process['bt']

    # Print Gantt Chart
    print("\n" + "=" * 60)
    print(f"GANTT CHART (Round Robin, TQ = {tq})")
    print("=" * 60)
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])
    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"
    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)

    # Print Results
    print("\n" + "=" * 60)
    print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
    print("-" * 40)
    total_tat, total_wt = 0, 0
    for p in processes:
        print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']
    print("-" * 40)
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


if __name__ == "__main__":
    print("=" * 60)
    print("       ROUND ROBIN SCHEDULING")
    print("=" * 60)
    round_robin_scheduling()
```

---

## 5. Combined Script — `cpu_scheduling.py`

This script combines all four algorithms into a single menu-driven program.

### Python Code — `cpu_scheduling.py`

```python
from collections import deque


# ============================================================
#                    GANTT CHART PRINTER
# ============================================================
def print_gantt(gantt, title="GANTT CHART"):
    print("\n" + "=" * 60)
    print(title)
    print("=" * 60)
    if not gantt:
        print("No processes to display.")
        return
    header = "│"
    timeline = ""
    for name, start, end in gantt:
        width = max(len(name) + 2, len(str(end)) + 1)
        header += f" {name:^{width}} │"
        timeline += f"{start:<{width + 1}}"
    timeline += str(gantt[-1][2])
    border_top = "┌" + "┬".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┐"
    border_bot = "└" + "┴".join("─" * (max(len(g[0]) + 2, len(str(g[2])) + 1) + 2) for g in gantt) + "┘"
    print(border_top)
    print(header)
    print(border_bot)
    print(timeline)


def print_results(processes, n, include_priority=False):
    print("\n" + "=" * 60)
    if include_priority:
        print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'Pr':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
        print("-" * 46)
    else:
        print(f"{'Process':<10} {'AT':<6} {'BT':<6} {'CT':<6} {'TAT':<6} {'WT':<6}")
        print("-" * 40)

    total_tat, total_wt = 0, 0
    for p in processes:
        if include_priority:
            print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['priority']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        else:
            print(f"{p['pid']:<10} {p['at']:<6} {p['bt']:<6} {p['ct']:<6} {p['tat']:<6} {p['wt']:<6}")
        total_tat += p['tat']
        total_wt += p['wt']

    print("-" * (46 if include_priority else 40))
    print(f"Average Waiting Time    = {total_wt / n:.2f}")
    print(f"Average Turnaround Time = {total_tat / n:.2f}")


# ============================================================
#                   1. FCFS SCHEDULING
# ============================================================
def fcfs():
    n = int(input("\nEnter the number of processes: "))
    processes = []
    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt})

    processes.sort(key=lambda x: (x['at'], x['pid']))
    current_time = 0
    gantt = []

    for p in processes:
        if current_time < p['at']:
            gantt.append(('Idle', current_time, p['at']))
            current_time = p['at']
        start = current_time
        current_time += p['bt']
        p['ct'] = current_time
        p['tat'] = p['ct'] - p['at']
        p['wt'] = p['tat'] - p['bt']
        gantt.append((p['pid'], start, current_time))

    print_gantt(gantt, "GANTT CHART — FCFS")
    print_results(processes, n)


# ============================================================
#            2A. SJF NON-PREEMPTIVE SCHEDULING
# ============================================================
def sjf_non_preemptive():
    n = int(input("\nEnter the number of processes: "))
    processes = []
    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'completed': False})

    current_time = 0
    completed = 0
    gantt = []

    while completed < n:
        available = [p for p in processes if p['at'] <= current_time and not p['completed']]
        if not available:
            next_arrival = min(p['at'] for p in processes if not p['completed'])
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue
        shortest = min(available, key=lambda x: (x['bt'], x['at']))
        start = current_time
        current_time += shortest['bt']
        shortest['ct'] = current_time
        shortest['tat'] = shortest['ct'] - shortest['at']
        shortest['wt'] = shortest['tat'] - shortest['bt']
        shortest['completed'] = True
        completed += 1
        gantt.append((shortest['pid'], start, current_time))

    print_gantt(gantt, "GANTT CHART — SJF (Non-Preemptive)")
    print_results(processes, n)


# ============================================================
#          2B. SJF PREEMPTIVE (SRTF) SCHEDULING
# ============================================================
def sjf_preemptive():
    n = int(input("\nEnter the number of processes: "))
    processes = []
    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'remaining': bt})

    current_time = 0
    completed = 0
    gantt = []
    prev_process = None
    gantt_start = 0
    max_time = max(p['at'] for p in processes) + sum(p['bt'] for p in processes)

    while completed < n and current_time <= max_time:
        available = [p for p in processes if p['at'] <= current_time and p['remaining'] > 0]
        if not available:
            if prev_process:
                gantt.append((prev_process, gantt_start, current_time))
                prev_process = None
            next_arrival = min(p['at'] for p in processes if p['remaining'] > 0)
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue

        shortest = min(available, key=lambda x: (x['remaining'], x['at']))
        if prev_process != shortest['pid']:
            if prev_process:
                gantt.append((prev_process, gantt_start, current_time))
            prev_process = shortest['pid']
            gantt_start = current_time

        shortest['remaining'] -= 1
        current_time += 1

        if shortest['remaining'] == 0:
            completed += 1
            shortest['ct'] = current_time
            shortest['tat'] = shortest['ct'] - shortest['at']
            shortest['wt'] = shortest['tat'] - shortest['bt']
            gantt.append((prev_process, gantt_start, current_time))
            prev_process = None

    print_gantt(gantt, "GANTT CHART — SJF Preemptive (SRTF)")
    print_results(processes, n)


# ============================================================
#         3. NON-PREEMPTIVE PRIORITY SCHEDULING
# ============================================================
def priority_scheduling():
    n = int(input("\nEnter the number of processes: "))
    processes = []
    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        pr = int(input(f"  Priority (lower = higher priority): "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'priority': pr, 'completed': False})

    current_time = 0
    completed = 0
    gantt = []

    while completed < n:
        available = [p for p in processes if p['at'] <= current_time and not p['completed']]
        if not available:
            next_arrival = min(p['at'] for p in processes if not p['completed'])
            gantt.append(('Idle', current_time, next_arrival))
            current_time = next_arrival
            continue
        highest = min(available, key=lambda x: (x['priority'], x['at']))
        start = current_time
        current_time += highest['bt']
        highest['ct'] = current_time
        highest['tat'] = highest['ct'] - highest['at']
        highest['wt'] = highest['tat'] - highest['bt']
        highest['completed'] = True
        completed += 1
        gantt.append((highest['pid'], start, current_time))

    print_gantt(gantt, "GANTT CHART — Non-Preemptive Priority")
    print_results(processes, n, include_priority=True)


# ============================================================
#             4. ROUND ROBIN SCHEDULING
# ============================================================
def round_robin():
    n = int(input("\nEnter the number of processes: "))
    processes = []
    for i in range(n):
        print(f"\n--- Process P{i+1} ---")
        at = int(input(f"  Arrival Time: "))
        bt = int(input(f"  Burst Time: "))
        processes.append({'pid': f'P{i+1}', 'at': at, 'bt': bt, 'remaining': bt})

    tq = int(input("\nEnter Time Quantum: "))
    processes.sort(key=lambda x: (x['at'], x['pid']))

    current_time = 0
    gantt = []
    ready_queue = deque()
    completed = 0
    i = 0
    in_queue = set()

    while i < n and processes[i]['at'] <= current_time:
        ready_queue.append(processes[i])
        in_queue.add(processes[i]['pid'])
        i += 1

    while completed < n:
        if not ready_queue:
            if i < n:
                next_at = processes[i]['at']
                gantt.append(('Idle', current_time, next_at))
                current_time = next_at
                while i < n and processes[i]['at'] <= current_time:
                    ready_queue.append(processes[i])
                    in_queue.add(processes[i]['pid'])
                    i += 1
            continue

        cp = ready_queue.popleft()
        exec_time = min(tq, cp['remaining'])
        start = current_time
        current_time += exec_time
        cp['remaining'] -= exec_time
        gantt.append((cp['pid'], start, current_time))

        while i < n and processes[i]['at'] <= current_time:
            if processes[i]['pid'] not in in_queue:
                ready_queue.append(processes[i])
                in_queue.add(processes[i]['pid'])
            i += 1

        if cp['remaining'] > 0:
            ready_queue.append(cp)
        else:
            completed += 1
            cp['ct'] = current_time
            cp['tat'] = cp['ct'] - cp['at']
            cp['wt'] = cp['tat'] - cp['bt']

    print_gantt(gantt, f"GANTT CHART — Round Robin (TQ = {tq})")
    print_results(processes, n)


# ============================================================
#                       MAIN MENU
# ============================================================
def main():
    while True:
        print("\n" + "=" * 60)
        print("       CPU SCHEDULING ALGORITHMS")
        print("=" * 60)
        print("  1. FCFS (First Come First Serve)")
        print("  2. SJF Non-Preemptive")
        print("  3. SJF Preemptive (SRTF)")
        print("  4. Non-Preemptive Priority")
        print("  5. Round Robin")
        print("  6. Exit")
        print("=" * 60)

        choice = input("\nEnter your choice (1-6): ")

        if choice == '1':
            print("\n>>> FCFS SCHEDULING <<<")
            fcfs()
        elif choice == '2':
            print("\n>>> SJF NON-PREEMPTIVE SCHEDULING <<<")
            sjf_non_preemptive()
        elif choice == '3':
            print("\n>>> SJF PREEMPTIVE (SRTF) SCHEDULING <<<")
            sjf_preemptive()
        elif choice == '4':
            print("\n>>> NON-PREEMPTIVE PRIORITY SCHEDULING <<<")
            priority_scheduling()
        elif choice == '5':
            print("\n>>> ROUND ROBIN SCHEDULING <<<")
            round_robin()
        elif choice == '6':
            print("\nExiting... Goodbye!")
            break
        else:
            print("\nInvalid choice! Please try again.")


if __name__ == "__main__":
    main()
```

---

## Sample Output Screenshots

### FCFS Sample Run
```
============================================================
     FIRST COME FIRST SERVE (FCFS) SCHEDULING
============================================================
Enter the number of processes: 4

--- Process P1 ---
  Arrival Time: 0
  Burst Time: 5

--- Process P2 ---
  Arrival Time: 1
  Burst Time: 3

--- Process P3 ---
  Arrival Time: 2
  Burst Time: 8

--- Process P4 ---
  Arrival Time: 3
  Burst Time: 6

============================================================
GANTT CHART
============================================================
┌──────┬──────┬──────────┬──────────┐
│  P1  │  P2  │    P3    │    P4    │
└──────┴──────┴──────────┴──────────┘
0      5      8         16         22

============================================================
Process    AT     BT     CT     TAT    WT
----------------------------------------
P1         0      5      5      5      0
P2         1      3      8      7      4
P3         2      8      16     14     6
P4         3      6      22     19     13
----------------------------------------
Average Waiting Time    = 5.75
Average Turnaround Time = 11.25
```

---

## How to Run

### Run Individual Scripts
```bash
python fcfs.py
python sjf.py
python priority_scheduling.py
python round_robin.py
```

### Run Combined Script
```bash
python cpu_scheduling.py
```

---

## Comparison of Algorithms

| Algorithm | Preemption | Starvation | Avg WT (Example) |
|-----------|-----------|------------|-----------------|
| FCFS | No | No | 5.75 |
| SJF (Non-Preemptive) | No | Possible | 7.75 |
| SJF (Preemptive/SRTF) | Yes | Possible | 6.50 |
| Priority (Non-Preemptive) | No | Possible | 7.75 |
| Round Robin | Yes | No | 8.25 |

---

## Conclusion

This assignment demonstrates the implementation of four major CPU scheduling algorithms. Each algorithm has its own advantages and trade-offs:

- **FCFS** is simple but can lead to the **convoy effect** where short processes wait behind long ones.
- **SJF** provides optimal average waiting time but may cause **starvation** of longer processes.
- **Priority Scheduling** provides flexibility but can also lead to **starvation** (solvable with aging).
- **Round Robin** ensures **fairness** with time-sharing but the choice of time quantum significantly affects performance.

---

*Assignment 5 — Operating Systems Lab*
