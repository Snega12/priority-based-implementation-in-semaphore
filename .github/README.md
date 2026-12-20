# Priority-based Linux semaphores

When a semaphore is released, which waiting thread should get the next turn? This C experiment explores how a thread’s priority can affect that choice.

## Demo video

[![Watch the Queue Lab simulation of FIFO and priority-based semaphore scheduling](https://raw.githubusercontent.com/Snega12/priority-based-implementation-in-semaphore/master/docs/preview.jpg)](https://snega12.github.io/priority-based-implementation-in-semaphore/)

**[▶ Watch the 37-second demo](https://snega12.github.io/priority-based-implementation-in-semaphore/)** · [Download MP4](https://github.com/Snega12/priority-based-implementation-in-semaphore/raw/refs/heads/master/docs/demo.mp4)

At tick 4, FIFO gives the permit to the export. Priority gives it to the urgent alert, cutting the alert’s wait from eight ticks to one.

## Interactive demo

**[▶ Launch Queue Lab](https://snega12.github.io/Snega12/queue-lab/)** · [Simulator source and tests](https://github.com/Snega12/Snega12/tree/main/queue-lab)

Choose **Late arrival** and press **Reset**, then **Play**, to follow the alert. Switch to **Long wait** to see how aging cuts the export’s wait from thirteen ticks to six.

Queue Lab runs a scheduling model in the browser. The timings are simulated. Aging is included for comparison and is separate from the kernel experiment.

## Explore the C implementation

- [Semaphore operations](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/kernel/locking/semaphore.c) contain the acquisition and release paths.
- [Priority queue](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/kernel/locking/priority_queue.c) selects the waiting task with the smallest numerical priority.
- [Queue definitions](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/include/linux/priority_queue.h) describe the task entries and list.

The [original Linux README](https://github.com/Snega12/priority-based-implementation-in-semaphore/blob/master/README) contains the upstream documentation and build references.
