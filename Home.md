### Performance testing principles
* **Data Collection**: Gather performance metrics from different Python builds with various feature sets enabled at runtime.
* **Data Volume**: Run the benchmark under small and heavy loads to measure how the performance scales, uncovering any fixed overhead.
* **Baseline Comparison**: Pick a baseline or compare how the different Python builds and their configurations stack up against each other.
* **Process Automation**: Automate data collection as much as possible to speed up the process and minimize human error.
* **Controlled Environment**: Use a Docker container to reproduce a consistent environment across different systems and platforms.
* **Repetition**: Repeat each run at least a few times to mitigate random system noise.
* **Outliers Removal**: Identify anomalies and remove the associated outliers from the collected data, which may be skewing your results.
* **Best Time**: Remove variable factors by considering only the best timing within each set of runs, which is the most accurate measurement.

To evaluate the performance of multi-threaded code, choose a computationally intensive or CPU-bound problem to solve. 

