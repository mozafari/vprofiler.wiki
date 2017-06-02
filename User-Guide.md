## General Architecture
VProfiler's codebase has two distinct components.  First, VProfiler instruments your code and adds calls to enable tracking of latency throughout your system.  Second, VProfiler runs post processing on the logs produced by the instrumented code to build a variance tree.  The post processing selects the top k nodes within the variance tree contributing to variance in the system and returns them to the user.  If the user deems these k nodes not specific enough, VProfiler then instruments a function chosen by the user which is farther down in the call graph than the one currently picked.  VProfiler iterates through this process until the user determines the results appropriate.

## Using VProfiler
### Annotating Your Source Code
To tell VProfiler what you define as a transaction, you must annotate your source code.  To mark the beginning of a transaction, call `SESSION_START(siid)` where `siid` is a unique string representing the ID of the current semantic interval.  If a thread begins working on the behalf of a specific semantic interval, call `SWITCH_SI(siid)` where `siid` is the string ID of the semantic interval the thread is switching to work on behalf of.  Finally, when a transaction ends, call `SESSION_END(success)` where success is 1 if the transaction was successful and 0 otherwise.

### Instrumenting Your Synchronization Calls

To properly construct the variance tree, VProfiler instruments all synchronization functions.  To allow VProfiler to do this, you must construct a text file with one synchronization function per line laid out as follows:

`<fully qualified function name> <function type>`

Here, `<fully qualified function name>` is the fully qualified function name and `<function type>` is the type of synchronization function this function is.  `<function type>` may take one of the following values:

|  Function Type  |
|-----------------|
| MUTEX_LOCK      |
| MUTEX_UNLOCK    |
| CV_WAIT         |
| CV_SIGNAL       |
| CV_BROADCAST    |
| QUEUE_ENQUEUE   |
| QUEUE_DEQUEUE   |
| MESSAGE_SEND    |
| MESSAGE_RECEIVE |