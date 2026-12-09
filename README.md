# Web application performance and load testing

A performance study of a PHP social networking application using Locust and Apache JMeter for load generation and Xdebug and KCacheGrind for function-level profiling.

[Read the experimental report](report.pdf). This repository contains the report and methodology summary. The load scripts and original execution environment were developed locally and are unavailable here.

## Experimental design

- **Load testing.** Targeted 1,000 concurrent users at a ramp-up rate of 10 users per second. Compared response times, throughput, failure rates, and latency distributions.
- **Stress testing.** Increased load in stages to observe degradation and service disruption. One threshold used in the analysis was a dashboard response time above 60 seconds.
- **Soak testing.** Sustained a steady load to look for changes in resource use and performance over time.

Five weighted scenarios covered dashboard access, browsing posts and comments, interactions such as likes and comments, and mixed GET and POST requests.

## Findings

The profiling analysis investigated high self-time functions and their callers. It identified expensive database calls, repeated execution paths, and include overhead. Under the conditions studied, Locust and JMeter showed similar response-time and throughput trends. The report discusses the observed failure patterns, tool differences, and proposed optimizations.

### Example bottleneck

In the Xdebug profile for the HumHub login route, `file_put_contents`
accounted for **71.45% of recorded self time across 24 calls**.
`PDOStatement::execute` accounted for 10.46% across 28 calls. File writes
were the first optimization candidate in that capture. These percentages
refer to the profiled request. See the flat profile on page 31 of the
[report](report.pdf#page=31).
