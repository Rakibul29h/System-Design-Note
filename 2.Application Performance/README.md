# Application Performance & Optimization

## 1. The Problem: Our Application Is Getting Slow

We started with a **Modular Monolithic Architecture** to make our development process faster and easier to manage.

However, our application is now receiving a significant amount of traffic. As a result, users are experiencing poor performance, and our client is becoming increasingly frustrated.

**What should we do next?**

Before considering an architectural change, we should first understand the application's performance and identify the actual bottlenecks.

Our first step is to **measure, analyze, and optimize application performance.**

---

## 2. What Is Application Performance?

Application performance refers to how well a software application operates under specific conditions.

It encompasses several key aspects:

- **Responsiveness:** How quickly the application responds to user requests.
- **Stability:** How consistently the application operates without failures.
- **Scalability:** How well the application handles increasing workloads.
- **Resource Utilization:** How efficiently the application uses available resources.
- **User Experience:** How smoothly users can interact with the application.

### Application Performance in Backend Systems

For a backend application, performance primarily measures how quickly and efficiently a system processes requests under a given workload.

It depends on several factors:

- Request volume
- Backend data
- Hardware capacity
- Available resources
- Nature and complexity of operations

---

## 3. How to Identify Performance Problems?

Identifying performance problems requires continuous monitoring and an understanding of the system's normal behavior.

We can identify performance issues through four major approaches.

### 3.1 Monitoring Metrics

Monitoring system metrics helps us identify abnormal behavior.

| Indicator | Description |
|---|---|
| Increased Response Time | Requests take longer than usual to complete. |
| Higher Error Rates | Frequent crashes, failed transactions, or application errors. |
| Resource Utilization | Unusual CPU usage, memory exhaustion, or high network consumption. |
| Log Analysis | Reviewing logs to identify errors, warnings, and performance-related events. |

### 3.2 User Feedback

Users are often the first to notice performance problems.

- **Complaints about Slowness:** Users report sluggish performance or unresponsive applications.
- **Increased Support Tickets:** More support requests related to delays and performance issues.

### 3.3 Proactive Checks

We should not wait for users to report problems. Instead, we should proactively test our application.

- **Load Testing:** Simulate high-traffic scenarios to understand how the application behaves under pressure.
- **Performance Profiling:** Identify code sections that consume excessive CPU, memory, or execution time.
- **Benchmarking:** Compare current performance against established benchmarks or previous performance levels.

### 3.4 Visual Indicators

Some performance problems are also visible through the user interface.

- Slow loading animations or progress bars.
- Laggy user interfaces.
- Unresponsive text inputs.
- Delayed visual updates.

> Performance problems often manifest through multiple indicators. A single slow request might not be concerning, but consistent delays, increasing resource utilization, and user complaints require investigation.

---

## 4. The Queue-Based Perspective of Performance

> **"Every performance problem is the result of some queue building somewhere."**

A queue forms when incoming work arrives faster than a resource can process it.

When requests cannot be processed immediately, they wait for available resources. If this continues, the queue grows, increasing response time and potentially causing timeouts.

### Where Can Queues Build Up?

There are four major areas where queues can develop.

### 4.1 Network

Network-related bottlenecks can prevent requests and responses from being transferred efficiently.

- **Increased Latency:** Higher ping times, slow uploads/downloads, and frequent timeouts.
- **Packet Loss:** Dropped packets require retransmission, increasing waiting time.
- **Full Send/Receive Buffers:** Network buffers become full, preventing efficient data transmission.

### 4.2 Database

Database bottlenecks are common in backend applications.

- **Slow Query Execution:** Complex or inefficient queries take too long to execute.
- **Database Connection Pool Exhaustion:** All available database connections are occupied, forcing new requests to wait.
- **Disk I/O Bottleneck:** Reading and writing operations become slower because disk resources cannot keep up with demand.

### 4.3 Operating System

The operating system manages hardware resources and process execution.

- **High CPU Utilization:** Processes consume most of the available CPU capacity.
- **Excessive Memory Usage:** Insufficient memory can cause swapping, moving data between RAM and disk.
- **Long Process Wait Times:** Processes wait for CPU, memory, or I/O resources.

### 4.4 Application Code

Inefficient application code can create processing bottlenecks.

- **Inefficient Algorithms:** High computational complexity increases execution time.
- **Redundant Calculations:** Repeated calculations waste CPU resources.
- **Code Deadlocks:** Threads or processes wait indefinitely for resources held by one another, preventing progress.

### Important Considerations

1. Every queue has a limited capacity. Exceeding that capacity creates backlogs and delays.
2. Identify bottlenecks where queues remain full or continue growing.
3. Analyze CPU, memory, network utilization, and queue lengths together.
4. Monitor performance trends and compare them against normal baselines.

By adopting a queue-based perspective, we can identify performance issues early, diagnose their root causes, and implement targeted optimizations.

---

## 5. What Are the Root Causes of Performance Problems?

Performance bottlenecks generally originate from three major categories.

### 5.1 Inefficient or Slow Processing

This occurs when the code responsible for handling a task takes too long to execute.

Possible reasons include:

**Badly Written Code**
- Inefficient algorithms.
- Unnecessary calculations.
- Poor memory management.

**External Dependencies**
- Slow external APIs.
- Resource-intensive libraries.
- Third-party services with high response times.

### 5.2 Serial Resource Access

Serial resource access occurs when multiple tasks need the same resource, but only one task can access it at a time.

Other tasks must wait until the resource becomes available.

Examples:

- **Database Access:** Multiple requests compete for limited database connections.
- **Shared Files:** If a file can only be accessed by one process at a time, other processes must wait.
- **Serial Execution:** Tasks execute sequentially rather than concurrently. A bottleneck in one task delays the entire execution chain.

### 5.3 Limited Resource Capacity

Physical hardware and system resources have finite capacity.

When incoming workloads exceed available capacity, requests start waiting in queues.

Examples:

- **CPU:** Limited processing capacity restricts how many tasks can execute simultaneously.
- **Memory:** Insufficient RAM can cause swapping and slow down the system.
- **Network Bandwidth:** Limited bandwidth creates delays in data transmission.
- **Disk:** Limited disk I/O capacity slows down read and write operations.

> **Note:** When designing a new system, we should minimize unnecessary queue formation. For existing systems, we should identify where queues are building up and address their root causes.

---

## 6. Fundamental Performance Principles

There are three fundamental principles for improving application performance:

1. Efficiency
2. Concurrency
3. Capacity

### 6.1 Efficiency

**Goal: Reduce the response time of a single request.**

Efficiency focuses on how effectively a system uses its available resources to process an individual request.

#### Efficient Resource Utilization

Resources involved in request processing:

- **I/O:** Memory, network, and disk operations.
- **CPU:** Computational operations and processing.

#### Efficient Logic

We can improve processing efficiency through:

- **Algorithms:** Choose algorithms with better time and space complexity.
- **Database Queries:** Optimize queries and avoid unnecessary database operations.
- **Data Structures:** Select appropriate data structures for the required operations.
- **Database Schema:** Design an efficient database schema.
- **Caching:** Store frequently accessed data to reduce repeated computations and resource access.

### 6.2 Concurrency

**Goal: Improve the system's ability to process multiple requests simultaneously.**

Concurrency allows multiple tasks to make progress during overlapping periods.

To achieve better concurrency, we need to consider:

**Hardware**
- Multiple CPU cores.
- Hardware capable of supporting parallel execution.

**Software**
- Design application code to utilize available CPU cores effectively.
- Use appropriate concurrency models and asynchronous operations.

**Queuing**
- Manage waiting requests efficiently.
- Prevent unnecessary blocking while resources are occupied.
- Apply appropriate backpressure when the system reaches its limits.

**Coherence**
- Maintain logical consistency when multiple operations execute concurrently.
- Manage shared resources and prevent race conditions.

### 6.3 Capacity

**Goal: Increase available resources to handle larger workloads.**

Capacity focuses on improving the hardware resources available to the application.

Major resources include:

- **CPU:** Increase processing power.
- **Memory:** Increase available RAM.
- **Disk:** Improve storage capacity and I/O performance.
- **Network:** Increase bandwidth and network capacity.

> Increasing hardware capacity can improve performance, but it does not automatically solve inefficient algorithms, slow queries, or software bottlenecks.

---

## 7. System Performance Objectives

A well-performing system should achieve two primary objectives.

### 7.1 Minimize Request-Response Latency

Latency measures the time required to complete a request.

It generally consists of:

- **Waiting/Idle Time:** Time spent waiting for resources or other operations.
- **Processing Time:** Time spent actively processing the request.

\[
\text{Total Latency} = \text{Waiting Time} + \text{Processing Time}
\]

**Objective:** Keep latency as low as possible to provide a responsive user experience.

### 7.2 Maximize Throughput

Throughput measures how many requests a system can successfully process within a given period.

\[
\text{Throughput} = \frac{\text{Processed Requests}}{\text{Unit of Time}}
\]

Throughput depends on:

- Request latency.
- Available system capacity.
- Resource availability.
- Workload characteristics.

**Objective:** Maintain sufficient processing capacity to handle incoming requests without allowing backlogs to grow.

---

## 8. Performance Measurement Metrics

To understand application performance, we need to monitor four fundamental metrics.

1. Latency
2. Throughput
3. Errors
4. Resource Saturation

### 8.1 Latency

**Definition:** The time required for the system to respond to a request.

- **Measurement:** Time units (milliseconds or seconds).
- **Focus:** How quickly the system responds to individual requests.
- **Impact:** Directly affects user experience.
- **Desired State:** As low as possible.

Useful measurements include:
- Average latency.
- Median latency (P50).
- P95 latency.
- P99 latency.

### 8.2 Throughput

**Definition:** The number of requests a system successfully processes within a specific period.

- **Measurement:** Requests per second (RPS) or requests per minute.
- **Focus:** The system's request-processing capability.
- **Impact:** Determines how much workload the system can handle.
- **Desired State:** Sufficient throughput to handle incoming traffic without continuously growing queues.

### 8.3 Errors

**Definition:** The percentage of requests that result in failures.

- **Measurement:** Error percentage or error count.
- **Focus:** System reliability and correctness.
- **Impact:** Failed requests disrupt functionality and frustrate users.
- **Desired State:** Minimize errors and maintain reliable request processing.

\[
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
\]

### 8.4 Resource Saturation

**Definition:** How close a system resource is to its maximum available capacity.

- **Measurement:** Percentage of resource utilization, queue depth, or other resource-specific indicators.
- **Focus:** How busy system resources are.
- **Impact:** High saturation can create bottlenecks and reduce system performance.
- **Desired State:** Maintain sufficient resource headroom to handle workload fluctuations without unnecessary overutilization.

Important resources to monitor:

- CPU utilization.
- Memory utilization.
- Disk I/O.
- Network utilization.
- Database connection pool usage.

---

## 9. Summary

Application performance is not simply about making code execute faster. It is about understanding how the entire system behaves under different workloads.

The key takeaways:

1. Measure application performance before making architectural decisions.
2. Identify bottlenecks through monitoring, profiling, load testing, and user feedback.
3. Think in terms of queues to understand where requests are waiting.
4. Investigate inefficient processing, serial resource access, and limited resource capacity.
5. Apply the three fundamental principles: Efficiency, Concurrency, and Capacity.
6. Continuously monitor Latency, Throughput, Errors, and Resource Saturation.

**Remember:**

> Don't optimize blindly. Measure first, identify the bottleneck, optimize the actual problem, and measure again.
