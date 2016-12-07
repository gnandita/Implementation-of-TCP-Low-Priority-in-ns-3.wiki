# This is a wiki for Assignment #FP3 in CS822

## Weekly progress

### Week 1 (September 15 - 21, 2016)

- Completed setting up a github repository for this project.
- Consulted the course instructor to get started with the understanding of TCP-LP.
- Successfully installed, initialised and configured git in the local machines.
- Updated the local repository with ns-3 source code.
- Synchronised the remote github repository with the local repository.

### Week 2 (September 22 - 28, 2016)

- Configured and compiled ns-3.25.
- Completed reading the paper "TCP-LP: A Distributed Algorithm for Low Priority Data Transfer."
- Understood the basic idea on working of TCP-LP.
- Summary of TCP-LP:
  - TCP-LP uses additional bandwidth which is not utilised by TCP Flows.
  - It detects the congestion earlier than TCP by using one-way packet delays.
  - Once congestion is identified, it drops its congestion window by half and starts the inference timer during which the congestion window is neither increased nor decreased.
  - If congestion is identified during the inference phase, it reduces the congestion window to 1 and resets the timer.
  - Else if the inference timer expires, it goes to Additive Increase phase. 

### Week 3 (September 29 - October 5, 2016)

- Compared the implementation of High Speed TCP in ns-2 and ns-3 as a reference to get an idea on how to go about mapping the ns-2 code to ns-3.
- Tried to understand the implementation of TCP-LP in ns-2, mapping with the algorithm presented in the paper.
- Consulted the course instructor for clarification of doubts in ns-2 code.
- We were able to map the following in ns-2 code with the paper:
  - Calculation of smoothed one-way packet delay.
  - Finding minimum and maximum one-way packet delay.
  - Identification of congestion and entrance to the inference phase.
  - Invoking Additive Increase of TCP Reno if not in the inference phase.

### Week 4 (October 6 - October 12, 2016)

- Read about HZ and remote HZ parameters.
- It is the timer interrupt frequency which indicates how frequently the system timer is reset or interrupted.
- It is used in the calculation of one way packet delay using the sender and receiver timestamps as below:
  - owd = receiver_timestamp*(1000/remote_hz) - sender_timestamp*(1000/hz).
  - HZ indicates the timer frequency of the sender and remote HZ indicates the timer frequency of the receiver.
  - The remote HZ is estimated and then updated.	

### Week 5 (October 13 - October 19, 2016)

- Consulted the course instructor on the implementation of TCP-LP in ns-3.
- Created TCP-LP class and defined member variables required for TCP-LP in the header file tcp-lp.h.
- Implemented the constructors, destructor and some common methods like  GetTypeId(), Fork(), GetName() in tcp-lp.cc in ns-3. 
- Implemented CongestionAvoidance() in tcp-lp.cc of ns-3 referring to tcp-lp.c of ns-2.
- Pushed the above changes to the github repository.

### Week 6 (October 20 - October 26, 2016)

- Implemented the remaining methods OwdCalculator, PktsAcked, RttSample in tcp-lp.cc of ns-3.
- Resolved the issues raised for cleaning the repository and difference in the behaviour of m_cWnd by multiplying m_cWnd with m_segmentSize.
- Ran check-style.py to format the new files according to the ns-3 coding standards.
- Pushed the code to github repository for review.

### Week 7 (October 27 - November 2, 2016)

- Added documentation for TCP-LP to tcp.rst.
- Extended tcp-variants-compare.cc to provide support for TCP-LP.
- Addressed the issue raised regarding ns-3 coding guidelines.
- Working on test suite for TCP-LP.

### Week 8 (November 3 - 9, 2016)

- Referred the test suite of TcpLedbat-test.cc to understand on the implementation of test suite for TcpLp.
- Tried to implement the methods IncrementTest and DecrementTest in Tcplp-test.cc.
- When TcpLp is not within inference, it goes to Additive Increase phase and this is tested in IncrementTest.
- When congestion is indicated for the first time, TcpLp goes to inference phase, congestion window is reduced to half and the inference timer is set. During this inference phase, if congestion is again detected, then congestion window is set to 1 and the inference timer is reset. This is being tested in DecrementTest.
 
### Week 9 (November 4 - 19, 2016)

- Implemented TcpLp Testsuite to verify the three test cases:
  - Comparison of TcpLp to TcpNewReno when TcpLp is not in inference phase.
  - When owd exceeds threshold for the first time, TcpLp goes into inference phase and the cwnd is decremented by half.
  - When owd exceeds threshold in the inference phase, TcpLp reduces the cwnd to 1.
- TcpLp was working as expected in the above testcases.
- Pushed the code to github repository.
- Successfully completed our project.

## Summary

Successfully completed the implementation of TCP-LP in ns-3.

### List of files modified:

- `examples/tcp/tcp-variants-comparison.cc`
- `src/internet/wscript`
- `src/internet/doc/tcp.rst`

### List of files newly added:

- `src/internet/model/tcp-lp.cc`
- `src/internet/model/tcp-lp.h`
- `src/internet/test/tcp-lp-test.cc`