# PDC Assignment 4: Parallel Programming and Performance Analysis

This project implements MPI point-to-point communication, collective operations and parallel performance analysis. The selected workload for Question 3 is Option 1: sum of n numbers using Python multiprocessing.

## Machine specifications

| Component               | Specification                |
| ----------------------- | ---------------------------- |
| CPU                     | 12th Gen Intel Core i5-1245U |
| VM cores / logical CPUs | 2 / 2                        |
| RAM available to VM     | 3.8 GiB                      |
| OS                      | Ubuntu 22.04.5 LTS (x86_64)  |
| Virtualization          | VMware                       |
| Python                  | 3.10.12                      |
| Open MPI                | 4.1.2                        |
| Matplotlib              | 3.10.9                       |

## Installation and execution

Run from the repository root. Question 3 is organized in a separate `question3/` directory.

```text
PDC-A4-RollNo/
├── question1/
├── question2/
├── question3/
│   ├── src/
│   ├── results/
│   ├── figures/
│   └── requirements.txt
└── README.md
```

```bash
sudo apt update
sudo apt install build-essential openmpi-bin libopenmpi-dev python3 python3-pip -y
cd question3
python3 -m pip install -r requirements.txt
mkdir -p results figures
python3 src/main.py
cd ..
```

The `python3 src/main.py` command runs the benchmarks, calculates metrics and generates all five figures. It overwrites the existing results with new measurements.

### Question 1: Point-to-point communication

```bash
cd question1
mpicc q1a.c -o q1a
mpicc q1b.c -o q1b
mpicc -std=c99 q1c.c -o q1c
mpirun --oversubscribe -np 4 ./q1a
mpirun --oversubscribe -np 4 ./q1b 1
mpirun --oversubscribe -np 6 ./q1b 1
mpirun --oversubscribe -np 4 ./q1b 2
mpirun --oversubscribe -np 6 ./q1b 2
mpirun --oversubscribe -np 3 ./q1c
cd ..
```

The message chain produced 94. Both ring versions exchanged the correct ranks, and the all-to-all exchange passed verification.

### Question 2: Collective operations

```bash
cd question2
mpicc q2a.c -o q2a
mpicc -std=c99 q2b.c -o q2b
mpicc q2c.c -o q2c
mpirun --oversubscribe -np 1 ./q2a
mpirun --oversubscribe -np 2 ./q2a
mpirun --oversubscribe -np 4 ./q2a
mpirun --oversubscribe -np 4 ./q2b 2 100000
mpirun --oversubscribe -np 2 ./q2c
mpirun --oversubscribe -np 4 ./q2c
cd ..
```

The array sum was 500000500000, the prime count was 9592, and matrix-vector multiplication produced `[168, 204, 240, 276, 312, 348, 384, 420]`. All required sum and matrix verification runs passed.

## Question 3: Performance results

The workload sums integers from 1 to n using a manual loop. Each configuration was repeated five times, and median execution times were used. There are 15 serial and 60 parallel measurements. Parallel timing includes worker creation, task distribution, computation and result collection.

The following table uses the saved [raw timings](question3/results/raw_timings.csv) and [metrics](question3/results/metrics.csv). Times are in seconds, cost and overhead in worker-seconds, and speedup, efficiency and serial fraction are ratios. The serial fraction is undefined for one worker.

|         n |   p |       Ts |       Tp | Speedup | Efficiency |    Cost | Overhead | Serial fraction |
| --------: | --: | -------: | -------: | ------: | ---------: | ------: | -------: | --------------: |
|   1000000 |   1 | 0.039153 | 0.046223 |  0.8470 |     0.8470 |  0.0462 |   0.0071 |             N/A |
|   1000000 |   2 | 0.039153 | 0.030533 |  1.2823 |     0.6412 |  0.0611 |   0.0219 |          0.5597 |
|   1000000 |   4 | 0.039153 | 0.035144 |  1.1141 |     0.2785 |  0.1406 |   0.1014 |          0.8635 |
|   1000000 |   8 | 0.039153 | 0.040787 |  0.9599 |     0.1200 |  0.3263 |   0.2871 |          1.0477 |
|  10000000 |   1 | 0.393375 | 0.423339 |  0.9292 |     0.9292 |  0.4233 |   0.0300 |             N/A |
|  10000000 |   2 | 0.393375 | 0.228162 |  1.7241 |     0.8621 |  0.4563 |   0.0629 |          0.1600 |
|  10000000 |   4 | 0.393375 | 0.251586 |  1.5636 |     0.3909 |  1.0063 |   0.6130 |          0.5194 |
|  10000000 |   8 | 0.393375 | 0.323893 |  1.2145 |     0.1518 |  2.5911 |   2.1978 |          0.7981 |
| 100000000 |   1 | 4.374655 | 3.973594 |  1.1009 |     1.1009 |  3.9736 |  -0.4011 |             N/A |
| 100000000 |   2 | 4.374655 | 2.286088 |  1.9136 |     0.9568 |  4.5722 |   0.1975 |          0.0452 |
| 100000000 |   4 | 4.374655 | 2.650003 |  1.6508 |     0.4127 | 10.6000 |   6.2254 |          0.4744 |
| 100000000 |   8 | 4.374655 | 2.457586 |  1.7801 |     0.2225 | 19.6607 |  15.2860 |          0.4992 |

## Performance figures

All performance figures are included in the figures folder inside question 3 folder

## Performance analysis

The experiment shows that increasing the number of workers does not always reduce execution time. The best execution time for all three tested problem sizes occurred with two workers. This is consistent with the virtual machine having only two available logical CPUs. For the largest workload of 100 million numbers, the serial median was 4.374655 seconds, while two workers completed the workload in 2.286088 seconds. This produced a speedup of 1.9136 and an efficiency of 95.68%, which is close to ideal performance for two workers.

For smaller workloads, process creation, task distribution, inter-process communication and result collection take a larger share of the execution time. The one-million-number workload achieved a speedup of only 1.2823 with two workers. With eight workers, its speedup fell below one, meaning the parallel program became slower than the serial implementation. Larger workloads provide more computation per worker, helping to distribute the fixed communication and initialization costs over more useful work.

Efficiency decreased significantly when the worker count increased beyond two. With 100 million numbers, efficiency dropped from 95.68% at two workers to 41.27% at four and 22.25% at eight. Oversubscription causes workers to compete for the same CPUs, increasing scheduling and context-switching costs. Total overhead for this workload increased from 0.1975 worker-seconds at two workers to 15.2860 worker-seconds at eight. These results demonstrate the scalability limitations of the available hardware.

According to Amdahl's law, the estimated serial fraction for the largest workload with two workers is approximately 4.52%, suggesting that most of the computation is parallelizable under this configuration. However, the estimated fraction increases at higher worker counts because the model also reflects practical overhead and resource contention. It should not be interpreted as a direct measurement of the serial code. The smallest workload at eight workers yields an estimate above one, and the largest workload at one worker shows efficiency above one and negative calculated overhead. These observations are retained as measured and may reflect timing variability, CPU frequency or scheduling differences rather than literal negative overhead. Overall, two workers provide the best performance on this VM, and additional workers do not provide proportional speedup.
