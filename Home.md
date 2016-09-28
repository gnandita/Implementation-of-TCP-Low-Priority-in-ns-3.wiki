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