[[images/aker_logo.png]]

1. <a href="#what">What Is Aker?</a>
2. <a href="#problem">What Problem Does Aker Solve?</a>
3. <a href="#principles">What Design Principles Underlie Aker?</a>
4. <a href="#how">How Does Aker Accomplish Its Goals?</a>

<a name="what" />
## What Is Aker?
Today's security challenges requires a different approach to monitor whats going in your environment, whether your business require HIPPA or PCI-DSS Compliance or not, you still need to be aware of whats going in within your environment, Aker acts as a SSH gateway (a choke point) that records all users sessions.


<a name="problem" />
## What Problem Does Aker Solve?
There are many published open-source approaches to record SSH sessions, the common thing is they all tried to adapt to the traditional SSH access pattern

[[images/traditional_ssh.png]]

This pattern lead to solutions that tries to log user activity on the endpoints (Linux servers), and push the logs to a centralized logging server, there is a simple problem in this approach.

* In many cases your users may have root access on the 
