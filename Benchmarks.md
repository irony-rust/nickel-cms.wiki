One of our aims: speed and safety.
For that we provide benchmarks for our argumentations.

## Methodology
For benchmarks we use three tools: `ab`, `wrk`, `siege`

Parameters:
- `ab -c 5000 -n 10000 URL`
- `wrk --latency -t12 -c100 -d10s URL`
- `siege -b -c 100 -t 10s URL`

## Hardware & Soft
- OS: `Ubuntu 16.04.1 LTS (Kernel 4.4.0-59)`
- CPU: `Intel Core i5 2500k (3.3 Gh, L3-cache 6B Mb)`
- RAM: `16 Gb (DDR3 1333 Mh)`
- SSD: `Kingstone PCI-Express, R: 1400Mb/s, W: 1000Mb/s`