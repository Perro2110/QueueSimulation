# M/M/c Queue Simulator

An event-driven simulator of an M/M/c queue, written in Java with a graphical interface. In an M/M/c system, packets arrive at random, wait in a single queue and are served by *c* identical servers.

A project for the Telecommunication Networks course, second year of the BSc in Computer Science at the University of Ferrara, 2023/24.

![Diagram of an M/M/c queue](M-M-c-queue-model-for-the-distributed-serverThis-is-a-graphical-representation-of-a%20%281%29.png)

## What it does

You choose the arrival rate λ, the service rate μ, the number of servers *c* and how long to simulate. The program draws the queue while it runs. At the end it gives:

- the average time spent in the queue, in the servers and in the whole system;
- the average number of packets in the queue and in the system.

The results are saved to text files, which the MATLAB scripts compare with the theory (Erlang B and C formulas).

![Simulated waiting times, as dots, lying on the theoretical curves as the load grows](Immagine%202024-08-27%20112137.png)

*Simulated times (dots) against the theoretical curves, as the load ρ grows.*

## Run

```bash
javac QueueSystemMMC.java
java QueueSystemMMC
```

The report, in Italian, is [here](Relazione%20del%20Progetto%20sul%20Sistema%20a%20Coda%20M_M_C%20%20-%20Di%20Nunzio%2C%20Perrotta%2C%20Negrini.pdf).

## Authors

Adriano Di Nunzio, Marco Perrotta and Lorenzo Negrini. If you want to build on this work, please get in touch first.
