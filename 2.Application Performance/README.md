# Application Performance & Optimization

> **Category:** System Design  
> **Topics:** Application Performance, Bottlenecks, Latency, Throughput, Resource Optimization

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. What Is Application Performance?](#2-what-is-application-performance)
- [3. How to Identify Performance Problems](#3-how-to-identify-performance-problems)
- [4. Understanding Queues and Bottlenecks](#4-understanding-queues-and-bottlenecks)
- [5. Root Causes of Performance Problems](#5-root-causes-of-performance-problems)
- [6. Core Performance Principles](#6-core-performance-principles)
- [7. System Performance Objectives](#7-system-performance-objectives)
- [8. Performance Measurement Metrics](#8-performance-measurement-metrics)
- [9. Tail Latency](#9-tail-latency)
- [10. Network Latency](#10-network-latency)
- [11. Memory Access Latency](#11-memory-access-latency)
- [12. Disk Access Latency](#12-disk-access-latency)
- [13. CPU Latency](#13-cpu-latency)
- [14. Core System & Network Latencies](#14-core-system--network-latencies)
- [15. Quick Unit Conversions](#15-quick-unit-conversions)

---

## 1. Introduction

We started with a **Modular Monolithic Architecture** to make our development process faster. However, as the application grows, it starts receiving a lot of traffic and experiencing poor performance.

This makes our client anxious and unhappy.

### What can we do next?

Before considering a major architectural change, we should first try to improve the application's performance.

To do that, we need to understand application performance, identify bottlenecks, and optimize the resources responsible for slow processing.

## 2. What Is Application Performance?

Application performance refers to how well a software application operates in terms of various metrics.

It encompasses several key aspects:

- **Responsiveness:** How quickly the application responds to user requests.
- **Stability:** How consistently the application operates.
- **Scalability:** How well the application handles increasing workloads.
- **Resource Utilization:** How efficiently the application uses available resources.
- **User Experience:** How smoothly users interact with the application.

### Application Performance in Backend Systems

For a backend application, performance measures how fast and responsively a system operates under:

- A given workload.
- Backend data.
- Request volume.
- A given hardware configuration.
- Available system capacity.

In other words, backend performance depends on the workload, data, incoming requests, and available hardware resources.

## 3. How to Identify Performance Problems

Identifying performance problems requires understanding the normal behavior of a system and recognizing unusual changes.

There are several ways to identify performance issues:

1. Monitoring Metrics
2. User Feedback
3. Proactive Checks
4. Visual Indicators

### 3.1 Monitoring Metrics

**Increased Response Times**

- Pages take longer to load.
- Processing user inputs becomes slower.
- Applications become unresponsive.

**Higher Error Rates**

- Frequent application crashes.
- Failed transactions.
- Increased application errors.

**Resource Utilization**

- Spikes in CPU usage.
- Memory exhaustion.
- High network bandwidth consumption.

**Log Analysis**

Reviewing system logs may reveal specific errors, warnings, or performance-related events.

### 3.2 User Feedback

**Complaints About Slowness**

Users report sluggish performance, unresponsive applications, or frequent delays.

**Increased Support Tickets**

An increase in support tickets related to performance problems indicates the need for further investigation.

### 3.3 Proactive Checks

**Load Testing**

Simulating high-traffic scenarios to understand how the system handles increased pressure can reveal potential bottlenecks.

**Performance Profiling**

Identifying code sections that consume excessive resources can help pinpoint areas for optimization.

**Benchmarking**

Comparing performance against established benchmarks or previous performance levels can highlight performance regressions.

### 3.4 Visual Indicators

- **Slow Loading Animations or Progress Bars:** Elements taking longer than usual to finish may indicate performance issues.
- **Lag in User Interfaces:** Jumpy animations, unresponsive text inputs, or delayed visual updates can be warning signs.

> Performance problems often manifest through a combination of indicators. A single slow page load might not be concerning, but consistent delays, spikes in resource utilization, or user complaints warrant further investigation.

## 4. Understanding Queues and Bottlenecks

> **Every performance problem is the result of some queue building somewhere.**

A queue builds up when incoming requests or tasks must wait for a resource to become available or for previous tasks to finish processing.

### Where Can a Queue Build Up?

There are four major areas where queues can build up:

1. Network
2. Database
3. Operating System
4. Application Code

### 4.1 Network

**Increased Latency**

Ping times become higher, uploads and downloads take longer, and timeouts occur more frequently.

**Packet Loss**

Data packets get dropped, leading to incomplete information and retransmission requests, further extending waiting times.

**Full Send/Receive Buffers**

Queues on the network card or operating system fill up, preventing data from being sent or received efficiently.

### 4.2 Database

**Slow Query Execution**

Long waiting times for database queries to complete affect page loading times and user actions.

**Database Connection Pool Exhaustion**

All available database connections are in use, preventing new requests from being served and forcing users to wait.

**Disk I/O Bottleneck**

Queues for reading and writing data to the disk build up, affecting database operations and application responsiveness.

### 4.3 Operating System

**High CPU Utilization**

One or more processes consistently consume a large portion of CPU resources, leaving less processing power for other tasks.

**Excessive Memory Usage**

Applications or the system itself consume too much memory, causing swapping (moving data to disk) and slowing down overall performance.

**Long Process Wait Times**

Processes wait for other resources such as CPU, memory, or I/O operations, resulting in delays and decreased throughput.

### 4.4 Application Code

**Inefficient Algorithms**

Algorithms with high computational complexity take longer to complete tasks, consume more resources, and lead to slowdowns.

**Redundant Calculations**

Repeated calculations of the same data waste resources and can be optimized.

**Code Deadlocks**

Threads or processes get stuck waiting for each other, leading to resource starvation and cascading performance issues.

### Important Things to Remember

1. Every queue has limited capacity, and exceeding it creates a backlog and delays.
2. Look for bottlenecks where queues are consistently full or growing rapidly.
3. Analyze resource utilization (CPU, memory, network) alongside queue lengths to pinpoint bottlenecks.
4. Monitor trends and baselines to identify deviations from normal behavior that might indicate emerging performance problems.

By adopting this queue-based perspective, we can identify performance issues early, diagnose their root causes, and implement targeted solutions to keep the system running smoothly.

## 5. Root Causes of Performance Problems

There are three major reasons why performance problems occur.

### 5.1 Inefficient or Slow Processing

This refers to a situation where the code responsible for handling tasks takes too long to execute.

Possible reasons include:

**Badly Written Code**

- Inefficient algorithms.
- Unnecessary calculations.
- Poor memory management.

**External Dependencies**

Relying on slow external services or resource-intensive libraries can also increase processing time.

### 5.2 Serial Resource Access

This happens when accessing a resource requires tasks to be executed one after another, creating a queue as requests wait for their turn.

Examples:

**Database Access**

Multiple requests needing database connections will form a queue while waiting for available connections.

**Shared Files**

If only one thread can access a file at a time, other threads will have to wait in line.

**Serial Execution in Code**

If tasks are coded to run sequentially, one after another, any bottleneck in the chain will slow down the entire process.

### 5.3 Limited Resource Capacity

This refers to the physical limitations of the system.

For example, having only one CPU core means that only one task can be actively processed on that core at a time. Incoming requests beyond its processing capacity will have to wait.

Other limited resources include:

| Resource | Possible Bottleneck |
|---|---|
| CPU | Limited processing capacity |
| Memory | Insufficient memory can force the system to swap data to disk. |
| Network Bandwidth | Limited bandwidth creates queues for data transfer. |
| Disk | Slow read/write operations create I/O bottlenecks. |

> **Note:** We should always try to avoid unnecessary queue buildup when designing a new system or identify where queues are building up in an existing system.

## 6. Core Performance Principles

There are three fundamental principles for improving application performance:

1. **Efficiency**
2. **Concurrency**
3. **Capacity**

### 6.1 Efficiency

**Goal: Reduce response time on a single request.**

Efficiency focuses on optimizing how a single request is processed and reducing unnecessary resource consumption.

#### Efficient Resource Utilization

Optimize system resource utilization:

- Memory
- Network I/O
- Disk I/O
- CPU

#### Efficient Logic

Improve application logic through:

- Efficient algorithms.
- Optimized database queries.
- Efficient data storage.
- Appropriate data structures.
- Optimized database schemas.
- Caching.

### 6.2 Concurrency

**Goal: Reduce response time when handling concurrent requests.**

Concurrency focuses on handling multiple requests efficiently.

Important considerations:

| Area | Description |
|---|---|
| Hardware | Multiple CPU cores provide support for parallel processing. |
| Software | Application code should be designed to utilize multiple CPU cores where appropriate. |
| Queuing | Queues should be managed so that they do not unnecessarily block requests. |
| Coherence | Concurrent operations should maintain logical consistency. |

### 6.3 Capacity

**Goal: Increase hardware capacity to improve performance.**

When existing resources are insufficient, increasing hardware capacity can improve performance.

Important resources:

- CPU
- Memory
- Disk
- Network

### Summary

| Principle | Main Objective |
|---|---|
| Efficiency | Reduce response time for a single request. |
| Concurrency | Improve handling of concurrent requests. |
| Capacity | Increase available hardware resources. |

## 7. System Performance Objectives

A well-performing system generally focuses on two primary objectives.

### 7.1 Minimize Request-Response Latency

Latency is measured in units of time.

It represents how long a system takes to respond to a request.

Latency depends on:

- **Wait/Idle Time:** Time spent waiting for resources or other operations.
- **Processing Time:** Time required to execute the actual work.

### 7.2 Maximize Throughput

Throughput is measured as the rate of request processing.

It represents the number of requests a system can process per unit of time.

Throughput depends on:

- Latency.
- System capacity.

The system should have enough processing capacity to handle incoming requests without continuously building up backlogs.

## 8. Performance Measurement Metrics

There are four important metrics for measuring application performance:

1. Latency
2. Throughput
3. Errors
4. Resource Saturation

### 8.1 Latency

Latency measures how much time a system takes to respond to a request.

| Aspect | Description |
|---|---|
| Measurement | Time |
| Focus | How quickly the system responds to a request. |
| Impact | User experience. |
| Desired State | As low as possible. |

Lower latency helps maintain smooth interactions and a better user experience.

### 8.2 Throughput

Throughput measures the number of requests processed per unit of time.

It indicates the system's ability to handle concurrent requests.

| Aspect | Description |
|---|---|
| Measurement | Requests per unit of time. |
| Focus | Request processing capacity. |
| Impact | Number of users and requests supported. |
| Desired State | Greater than the incoming request rate to avoid growing backlogs. |

### 8.3 Errors

Errors represent the percentage of requests that result in failures.

They indicate the reliability and correctness of the system.

| Aspect | Description |
|---|---|
| Measurement | Error percentage. |
| Focus | System reliability and correctness. |
| Impact | Functional correctness and user satisfaction. |
| Desired State | Zero errors. |

### 8.4 Resource Saturation

Resource saturation measures how busy system resources are at a given time.

Examples:

- CPU utilization.
- Memory utilization.
- Network utilization.

| Aspect | Description |
|---|---|
| Measurement | Percentage. |
| Focus | How busy system resources are. |
| Impact | Hardware capacity requirements. |
| Desired State | Efficient utilization without bottlenecks. |

Over-saturation can lead to performance bottlenecks and may require hardware upgrades.

On the other hand, underutilization can indicate wasted resources.

### Additional Considerations

- Define realistic target values for each metric based on the system, user base, and workload.
- Monitor these metrics continuously to identify trends, bottlenecks, and potential issues.
- Optimize the system by reducing latency, improving throughput, minimizing errors, and optimizing resource utilization.
- Understand that these metrics interact with each other. Optimizing one metric might affect another, requiring a holistic approach.

## 9. Tail Latency

Tail latency refers to the response times of the slowest requests within a given set of requests.

It is typically measured using percentiles such as:

- **P99:** 99th percentile.
- **P99.9:** 99.9th percentile.

For example, P99 latency represents the response time below which 99% of requests are completed. The remaining 1% take longer.

### Why Is Tail Latency Important?

Average latency can hide the performance problems experienced by a small percentage of users.

A system might have a good average response time while some requests take significantly longer.

Important observations:

- Tail latency indicates the effects of request queuing.
- Tail latency gets worse with higher workloads.
- Average latency can hide the effects of tail latency.

### Additional Considerations

Always monitor tail latency alongside average latency to understand how the system performs for both typical and slow requests.

## 10. Network Latency

### Types of Network Connections

There are two types of network connections:

| Connection | Description |
|---|---|
| Internet (Public) | A publicly accessible network connecting different systems. |
| Intranet (Private) | A private network used within an organization or environment. |

An intranet is generally a more controlled and reliable connection and can be faster than a public internet connection within its network environment.

### Components of Network Latency

Network latency can originate from several stages.

#### 10.1 Data Transfer Latency

Every computer is connected through a network medium. Transferring data from point A to point B takes some time.

This time is called **Data Transfer Latency**.

#### 10.2 TCP Connection Latency

Establishing a TCP connection requires a connection handshake, which introduces additional latency.

#### 10.3 SSL/TLS Connection Latency

Establishing an SSL/TLS connection introduces additional overhead due to the handshake process.

### Approaches to Reduce Network Latency

#### A. TCP Connection Optimization

| Technique | Description |
|---|---|
| Connection Pooling (DB - App Server) | Reuse existing database connections instead of establishing new connections for every request. |
| Persistent Connections (Client - API Gateway) | Reuse HTTP connections to avoid repeated connection handshakes. HTTP/1.1 supports persistent connections. |
| SSL Session Caching | Reuse established SSL sessions to minimize handshake overhead, save bandwidth, and reduce latency. |

#### B. Data Transfer Optimization

| Technique | Description |
|---|---|
| Session/Data Caching | Cache frequently accessed data at the client or intermediate servers, such as an API Gateway, to avoid fetching it repeatedly from the origin server. |
| Static Data Caching | Cache static content such as logos, scripts, and images close to users using a CDN. |
| Data Format & Compression | Use efficient data formats, such as JSON over XML, and compression techniques to reduce transferred data size. |
| Binary Data - gRPC | Use protocols such as gRPC, which use binary data transfer to reduce unnecessary text parsing and serialization/deserialization overhead. |

#### C. Additional Considerations

**Minimize HTTP Requests**

Combine resources into fewer requests where appropriate to reduce round-trip times and network overhead.

**Optimize DNS Resolution**

Use a Content Delivery Network (CDN) with strategically placed caching servers to improve content delivery.

**Monitor and Analyze**

Continuously monitor network performance metrics such as:

- Latency.
- Throughput.
- Packet loss.

This helps identify bottlenecks and areas for further optimization.

## 11. Memory Access Latency

Memory access latency refers to the time required to access data stored in memory.

### Important Memory Considerations

#### 11.1 Finite Heap Memory

Applications have limited heap memory.

If the application reaches its heap memory limit, it may crash.

#### 11.2 Large Heap Memory

An application may occupy a large amount of system memory if it consumes too much heap memory.

#### 11.3 Garbage Collection (GC)

Garbage collection is responsible for reclaiming memory occupied by objects that are no longer needed.

The garbage collection algorithm can affect application latency.

#### 11.4 Finite Buffer Memory

Database buffers also have limited memory capacity.

### How to Minimize Memory Access Latency

1. **Avoid Memory Bloat:** Reduce the overall amount of data your application holds in memory at any given time.

2. **Weak/Soft References:** Utilize these reference types where appropriate to indicate data that can be reclaimed by the garbage collector if resources become scarce.

3. **Multiple Smaller Processes:** Splitting an application into smaller, focused processes can help reduce individual memory footprints.

4. **Garbage Collection Algorithm:** Choose an efficient GC algorithm and tune its parameters. Prefer algorithms with low pauses and efficient memory reclamation to minimize overhead during GC cycles.

5. **Batch Processing:** Process data in batches instead of individual items. This can improve memory efficiency and increase data locality within cache lines.

6. **Reuse Main Processes:** Avoid frequently creating and destroying processes when they can be reused. This minimizes memory allocation and deallocation overhead.

7. **Database Normalization:** Implement proper database normalization to avoid redundant data storage and minimize unnecessary data transfers.

8. **Computer Over Storage:** Prioritize processing data in memory where possible instead of relying on disk storage. This reduces access latency compared to fetching data from slower disks.

9. **Don't Store Unnecessary Data:** Analyze your data requirements and avoid storing information that can easily be calculated on demand.

## 12. Disk Access Latency

Disk I/O is significantly slower than memory access.

Disk operations are commonly involved in:

- Web content files.
- Logging.
- Database disk access.

**Database disk access is particularly important** because it can directly affect application performance.

### How to Minimize Disk Access Latency

#### 1. Sequential & Batch I/O

Disks are significantly faster at reading and writing data sequentially compared to random access.

Batching operations together and writing sequentially can dramatically improve performance.

#### 2. Asynchronous Logging (Worker Thread)

Offload logging to a separate worker thread to avoid blocking the main thread and slowing down critical operations.

#### 3. Web Content Caching

Cache static content such as images, scripts, and stylesheets closer to users using a CDN to minimize disk access on the origin server.

#### 4. Reverse Proxy / Load Balancer

Utilize these tools to distribute traffic across multiple servers, reducing the burden on individual disks and preventing bottlenecks.

Additionally, reverse proxies can cache content to further improve access times.

#### 5. Separate Hosting of Dynamic and Static Data

Host dynamic content, which frequently changes, on separate servers or storage systems from static content.

#### 6. Page Cache / Zero Copy

Utilize the operating system's page cache to keep frequently accessed data readily available in memory, minimizing repeated disk access.

#### 7. Query Optimization

Efficiently written database queries minimize disk access by retrieving only the necessary data.

#### 8. Data Caching

Cache frequently accessed database results within the application to reduce repeated disk access.

#### 9. Schema Optimization

Design the database schema with efficient data layout and appropriate indexing to minimize disk seeks and improve query execution speed.

#### 10. Higher IOPS, RAID, SSD Disk

Consider hardware upgrades such as:

- Disks with higher IOPS (Input/Output Operations Per Second).
- RAID configurations for improved data access parallelism.
- SSDs, which offer significantly faster access times compared to traditional HDDs.

## 13. CPU Latency

CPU latency refers to delays associated with processing tasks using the CPU.

### Common Causes

#### 13.1 Inefficient Algorithms

Algorithms with high computational complexity require more processing time and CPU resources.

This is an area where developers can directly improve performance.

#### 13.2 Context Switching

In computing, context switching is the process of storing the state of a process or thread so that it can be restored and resume execution later, while another previously saved process or thread state is loaded.

Context switching allows the operating system to switch between processes and threads.

However, excessive context switching introduces additional overhead.

### How to Minimize CPU Latency

- **Efficient Algorithms:** Use algorithms with better computational complexity.
- **Efficient Queries:** Optimize database queries to reduce unnecessary processing.
- **Batch/Async I/O:** Use batching and asynchronous I/O to reduce unnecessary waiting and processing overhead.
- **Single-Threaded Model:** Consider the single-threaded execution model when designing application processing.
- **Thread Pool Size:** Configure an appropriate thread pool size to manage concurrent processing.
- **Multi-Process in Virtual Environment:** Use multiple processes in a virtual environment where appropriate to distribute processing workloads.

## 14. Core System & Network Latencies

Understanding the relative cost of different system operations helps developers make better performance decisions.

The following table compares common operations.

To make these timescales intuitive, the right-hand column scales time so that **1 nanosecond (ns) = 1 human second**.

| Operation | Actual Time | Scaled Time |
|---|---:|---:|
| L1 cache reference | 0.5 ns | 0.5 seconds |
| Branch mispredict | 5 ns | 5 seconds |
| L2 cache reference | 7 ns | 7 seconds |
| Mutex lock/unlock | 25 ns | 25 seconds |
| Main memory (RAM) reference | 100 ns | ~1.5 minutes |
| Compress 1 KB with Snappy/Zippy | 3,000 ns (3 µs) | 50 minutes |
| Send 1 KB over 1 Gbps network | 10,000 ns (10 µs) | ~2.7 hours |
| SSD random read (4 KB) | 150,000 ns (150 µs) | ~1.7 days |
| Read 1 MB sequentially from memory | 250,000 ns (250 µs) | ~2.9 days |
| Round trip within same datacenter | 500,000 ns (0.5 ms) | ~5.8 days |
| Read 1 MB sequentially from SSD | 1,000,000 ns (1 ms) | ~11.6 days |
| Hard disk (HDD) seek | 10,000,000 ns (10 ms) | ~3.8 months |
| Read 1 MB sequentially from HDD | 20,000,000 ns (20 ms) | ~7.7 months |
| Packet round trip: CA → Netherlands → CA | 150,000,000 ns (150 ms) | ~4.7 years |

### Key Takeaway

Different system operations have significantly different latency costs.

- CPU cache access is extremely fast.
- RAM access is slower than CPU cache access.
- Network communication introduces additional latency.
- SSD access is slower than memory access.
- HDD access is considerably slower than SSD access.
- Long-distance network communication can introduce substantial latency.

Understanding these differences helps developers identify expensive operations and make informed optimization decisions.

## 15. Quick Unit Conversions

Understanding time units is essential when working with system performance and latency.

| Unit | Conversion |
|---|---|
| 1 millisecond (ms) | 1,000 microseconds (µs) |
| 1 microsecond (µs) | 1,000 nanoseconds (ns) |
| 1 second (s) | 1,000 milliseconds (ms) |
| 1 second (s) | 1,000,000 microseconds (µs) |
| 1 second (s) | 1,000,000,000 nanoseconds (ns) |

### Conversion Summary

```text
1 Second
  = 1,000 Milliseconds
  = 1,000,000 Microseconds
  = 1,000,000,000 Nanoseconds

1 Millisecond
  = 1,000 Microseconds

1 Microsecond
  = 1,000 Nanoseconds
```

---

## Final Notes

Application performance optimization is not just about writing faster code.

It requires understanding the entire system, including:

- Application logic.
- Algorithms and data structures.
- Database queries and connections.
- Network communication.
- Memory management.
- Disk I/O.
- CPU utilization.
- Concurrency and resource capacity.

**The most important principle is to identify where queues and bottlenecks are building up before applying optimization techniques.**

Always measure, identify the bottleneck, optimize, and measure again.

---

**Topics Covered:** System Design · Application Performance · Queues · Bottlenecks · Latency · Throughput · Concurrency · Network Optimization · Memory Management · Disk I/O · CPU Optimization
