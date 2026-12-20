# Priority-based Linux semaphores

When a semaphore is released, which waiting thread should get the next turn? This C experiment explores how a thread’s priority can affect that choice.

## Interactive demo

[![Open Queue Lab to compare FIFO, priority and aging across six tasks](https://raw.githubusercontent.com/Snega12/Snega12/main/queue-lab/demo.gif)](https://snega12.github.io/Snega12/queue-lab/)

**[▶ Launch Queue Lab](https://snega12.github.io/Snega12/queue-lab/)** · [Simulator source and tests](https://github.com/Snega12/Snega12/tree/main/queue-lab)

Try **Late arrival** and press **Step +1** to follow an urgent alert. It waits eight ticks under FIFO and one under fixed priority. Switch to **Long wait** to see how aging helps a lower-priority task.

Queue Lab runs a scheduling model in the browser. The timings are simulated. Aging is included for comparison and is separate from the kernel experiment.

## Explore the C implementation

- [Semaphore operations](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/kernel/locking/semaphore.c) contain the acquisition and release paths.
- [Priority queue](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/kernel/locking/priority_queue.c) selects the waiting task with the smallest numerical priority.
- [Queue definitions](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/include/linux/priority_queue.h) describe the task entries and list.

The [original Linux README](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/README) contains the upstream documentation and build references.
