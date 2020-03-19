# Tail Latency
PiBench can collect the latency of percentage of the total amount of request with the option `--latency_sampling=[0.0, 1.0]`.
This is the probability of the time of individual requests being measured.
A higher probability will result in more precise latency measurements, but also higher overhead.
The user is encouraged to try different percentages and compare latency and throughput numbers.
At the end of the execution the percentiles of the collected measurements is printed in nanoseconds (as seen above).