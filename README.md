# CPU_SCHEDULING

CPU Scheduling Simulator
A browser-based Operating Systems mini project implementing five CPU scheduling algorithms.

Features
Add/remove processes with process ID, arrival time, burst time, and priority.
FCFS, non-preemptive SJF, preemptive SRTF, non-preemptive Priority, and Round Robin.
Configurable Round Robin time quantum.
Gantt chart with CPU idle periods.
Completion, turnaround, waiting, and response time for each process.
Average waiting, turnaround, and response time.
Side-by-side comparison of all five algorithms.
Responsive interface; no installation required.

Run
Open the web in a modern web browser (Chrome, Edge, Firefox, or Safari).
Add processes or click Load sample.
Choose an algorithm and click Run simulation.
Click Compare all to compare all algorithms.

Scheduling conventions
FCFS: non-preemptive; earlier arrival runs first.
SJF: non-preemptive; shortest burst among arrived processes runs first.
SRTF: preemptive; shortest remaining burst runs first.
Priority: non-preemptive; lower numeric priority value means higher priority.
Round Robin: preemptive; each ready process receives up to the selected time quantum.

Ties are broken by arrival order, then input order.
Waiting time = turnaround time − burst time.
Turnaround time = completion time − arrival time.
Response time = first CPU start time − arrival time.
All times are integer CPU time units.

Project scope
This is an educational simulator. It models a single CPU and assumes integer arrival and burst times. It does not model context-switch overhead or I/O blocking.

you can access the live working simulator from this link:
https://cpu-scheduling-sim-os.netlify.app

<img width="940" height="435" alt="Screenshot 2026-12-12 215452" src="https://github.com/user-attachments/assets/885eae33-66d5-487d-b7b0-63d47cbd0b57" />
<img width="938" height="438" alt="Screenshot 2026-12-12 215520" src="https://github.com/user-attachments/assets/3d92d718-55b3-489b-abb5-bcdb8e11e4e8" />


