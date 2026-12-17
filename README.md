# CPU_SCHEDULING
# 💻 CPU Scheduling Simulator

An interactive and beginner-friendly **CPU Scheduling Simulator** designed to make learning Operating System concepts easier and more interesting.

Understanding CPU scheduling can sometimes be confusing when studying only theoretical concepts. So, I developed this project to help students visualize how different CPU scheduling algorithms work and understand how processes are handled by the CPU.

With this simulator, users can add processes, select scheduling algorithms, run simulations, and observe how each process gets executed through an interactive Gantt chart and step-by-step playback.

## 🌐 Live Demo

🚀 **Try the application here:**  
https://cpu-scheduling-sim-os.netlify.app/

## ✨ Features

- **Add Processes:** Create processes by entering Process ID, Arrival Time, Burst Time, and Priority.
- **Multiple Scheduling Algorithms:** Explore six scheduling approaches.
- **Interactive Simulation:** Run and observe CPU scheduling in action.
- **Step-by-Step Playback:** Watch how processes are selected and executed.
- **Live Ready Queue:** Understand how processes wait for CPU execution.
- **Gantt Chart Visualization:** View the execution sequence of processes.
- **Performance Comparison:** Compare different algorithms based on their performance.
- **Process Calculations:** Calculate Waiting Time, Turnaround Time, and Response Time.
- **Sample Processes:** Load predefined examples to experiment with different scenarios.
- **Export Results:** Download simulation results as CSV.
- **Responsive Interface:** Access the simulator through a web browser.

## ⚙️ Scheduling Algorithms Implemented

The simulator supports the following algorithms:

1. **First Come First Serve (FCFS)** – Processes are executed in the order they arrive.
2. **Shortest Job First (SJF)** – The process with the shortest burst time is selected first.
3. **Shortest Remaining Time First (SRTF)** – A preemptive scheduling algorithm that selects the process with the shortest remaining execution time.
4. **Priority Scheduling (Non-Preemptive)** – The highest-priority available process gets executed without interruption.
5. **Priority Scheduling (Preemptive)** – A running process can be interrupted when a higher-priority process arrives.
6. **Round Robin (RR)** – Each process gets a fixed amount of CPU time based on the selected time quantum.

## 🛠️ Technologies Used

- **HTML5** – Used to structure the application.
- **CSS3** – Used for styling, layout, and responsive design.
- **JavaScript** – Used to implement scheduling algorithms, simulation logic, calculations, and interactive features.
- **Netlify** – Used for deploying and hosting the application.

*Note: The live website does not expose its complete source code or framework details. The frontend technologies listed above should be verified against the actual project files before publishing.*

## 📊 Performance Metrics

The simulator helps users understand and compare:

- Waiting Time
- Turnaround Time
- Response Time
- Completion Time
- CPU Utilization
- Throughput
- Context Switches

## 🎯 Project Objective

The main objective of this project is to provide a practical understanding of CPU scheduling in Operating Systems.

Instead of simply learning definitions and formulas, students can experiment with different processes, observe their execution, and understand how scheduling algorithms affect CPU performance.

## 🚀 Getting Started

To run the project locally:

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the downloaded project folder.

3. Open `index.html` in your browser.

4. Start adding processes and exploring the different scheduling algorithms.

## 💡 What I Learned

Working on this project helped me understand:

- Practical implementation of Operating System concepts.
- How different CPU scheduling algorithms work.
- JavaScript logic and interactive web development.
- Process execution and performance calculations.
- Visualizing complex concepts through a user-friendly interface.
- Deploying a web application using Netlify.

## 🙌 A Small Note

This project was a great learning experience and an opportunity to connect theoretical Operating System concepts with practical implementation.

I hope this simulator makes learning CPU scheduling a little easier and more interesting for other students as well!

**Thanks for checking out my project!** ⭐


<img width="940" height="435" alt="Screenshot 2026-12-12 215452" src="https://github.com/user-attachments/assets/885eae33-66d5-487d-b7b0-63d47cbd0b57" />
<img width="938" height="438" alt="Screenshot 2026-12-12 215520" src="https://github.com/user-attachments/assets/3d92d718-55b3-489b-abb5-bcdb8e11e4e8" />


