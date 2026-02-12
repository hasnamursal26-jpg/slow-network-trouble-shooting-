# slow-network-trouble-shooting-
a beginner-friendly guide demonstrating basic slow network troubleshot steps using command line tools
# understanding the problem
Network latency or  slown connecations can cause application or web  page to fail or respon slowly . Diagnosing these issues requires hands on investigation rather than just relying on user report. This guide focuses on  use simple command-line tools to detect and diagnose slow network issues 
## 5-Steps Troubleshooting Process
1. *check network basics*
   Use "ping"and "ARP" commands verify connectivity to the gateway and ensure basic network functions are working
   2. * Test traget connectivity*
        Ping critical devices or external servers tocheck for packet loss and see if connectiobs are slow or intermittent
3. * Using visual monitoring tools*
     Tools like colasoft ping tool help observe patterns in network performance over time
     4. *Trace the route*
        Use ' traceroute' to identify where packets are being dropped. compare multiple traceroute test to dectect different paths or potential promblem areas.
  5 *Analyze and document findings*
  record patterns, summarize results and highlihts key issues. remember that no single tool tells the full story, so combining multiple test gives a clearer picture.
# KEY TAKEAWAYS
-slownetworks can cause applications or wensites run really slow or even not work at all 
- figuring out what's wrong usually means testing thing yourself,not just listening to what users say.
- using a few tools togther ( like ping, traceroute,and monitoring tools) gives a clearer picture of what's happening
- watching patterns in packet loss or high latency can help you spot promblems areas, like a bad switch or router
- keeping notes and documenting what you find makes troubleshooting way easier next time.


# RESOURCES 
This guide was mostly based on helpful video i watched:
[Watch the Troubleshooting Video](https://youtu.be/-dZ4-mTNRs8?si=86Zdtes3Rc1CjDQs)
