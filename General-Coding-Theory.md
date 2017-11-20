## Concurrency
**What is the difference between a process and a thread?**
Both processes and threads are independent sequences of execution. Threads, of the same process, run in a shared memory space, while processes run in separate memory spaces.

Each process provides the resources needed to execute a program. A process has a virtual address space, executable code, open handles to system objects, a security context, a unique process identifier, environment variables, a priority class, minimum and maximum working set sizes and at least one thread of execution. Each process is started with a single thread, often called the primary thread, but can create additional threads from any of its threads.

A thread is an entity within a process that can be scheduled for execution. All threads of a process share its virtual address space and system resources. Each thread maintains exception handlers, a scheduling priority, thread local storage, a unique thread identifier and a set of structures the system will use to save the thread context until it is scheduled. The thread context includes the thread's set of machine registers, the kernel stack, a thread environment block and a user stack in the address space of the thread's process. Threads can also have their own security context, which can be used for impersonating clients.

**What is a Windows Service and how does its lifecycle differ from a "standard" .EXE?**
**What is the maximum amount of memory any single process on Windows can address? Is this different that the maximum virtual memory for the system? How would this affect a system design?**
**What is the difference between an .EXE and a .DLL?**
**What is strong-typing and weak-typing? Which is preferred? Why?**
**Name at least three component containers that ship with the Windows Server Family**
**What is a PID? How is it useful when troubleshooting a system?**
**How many processes can listen on a single TCP/IP port?**

## .NET Theory
**What is the GAC? What problem does it solve?**