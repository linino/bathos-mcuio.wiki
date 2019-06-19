This page gives an overview of the most important bathos features.

# Events

This version of bathos is based on events and callbacks (or event handlers). This is a very common solution among simple operating systems designed for low end CPUs. The peculiar thing about bathos is that events are assigned their handler(s) at build time rather than runtime. So in practice there's a table storing information about events and their handlers, but such table lives in flash rather than RAM, which is a very precious resource on small microcontrollers. Another maybe interesting feature is that such table is built automatically. A user just needs to declare an event and its handler(s) like this:

    /* Event declaration */
    declare_event(foo);

    /* Event handler declaration, maybe in another file */
    static void foo_handler(struct event_handler_data *d)
    {
    }
    declare_event_handler(foo, NULL, foo_handler, NULL);

Then at runtime the event can be triggered like this:

    /* This point to some data related to the particular event instance */
    void *event_data;

    trigger_event(&event_name(foo), event_data);

Pointers to events to be delivered are stored in a circular buffer in RAM. Handlers (yes you
can have multiple handlers for the same event in different files of your project) for a given event
are invoked on next main loop, so they never run in interrupt context.


# Interrupt events and interrupt management

Another feature is that almost all architectures can manage interrupts in a "threaded" fashion. This
means that interrupt handlers run in main loop context, with interrupts enabled. To do this, a new class
of events (called "interrupt events") has been introduced. Interrupt events differ from regular events
because their occurrence is stored in a bitmask rather than a circular buffer. Interrupt handling happens
more or less as follows:

1. The very low level interrupt handler (whose address is stored in the cpu's vector table) only triggers an interrupt event (i.e. sets a bit in a bitmask) and masks out the relevant irq line, so that the os takes note that an interrupt is pending, but the cpu can go on processing. Note that the user can specify a custom low level handler to be called at this stage, without doing irq masking and deferring the actual handling.
2. The next time we enter the os main loop, the bitmask is examined to check for pending interrupt
events. Every time a pending event is found, the relevant handler is called. After that, the associated
irq line is unmasked again.

Here's how this things work for the ARM (cortex-m) architecture: `arch-arm/cpu-cortex-m` contains the
vector table and the irq handler for all interrupts:

    static inline int __get_vector(void)
    {
        int vector;

        asm("mrs %[out], ipsr" : [out] "=r"(vector) : : );
        return vector & 0xff;
    }
    ....
    static void default_irq_handler(void)
    {
         trigger_interrupt_event(VECTOR_TO_IRQNO(__get_vector()));
    }
    ....
    bathos_irq_handler vec_table[] VECTORS = {
        [0] = STACK_ADDR,
        [1] = _romboot_start,
        [2] = bathos_nmi_handler,
        [3] = _hard_fault_handler,
        [4 ... 14] = dummy_exc_handler,
        [15] = default_systick_handler,
        /* Irq */
        [16 ... 16 + CONFIG_NR_INTERRUPTS - 1] = default_irq_handler,
    };

Now, this is the only part which is strictly arch dependent. `trigger_interrupt_event()` does irq masking
via regular bathos calls (`bathos_mask_ack_irq()` / `bathos_unmask_irq()`).
Actually, interrupt events have default handlers both for the "low level" version (the one which is called in interrupt context) and for the "high level" version (the one which is called in a deferred fashion and in main context). They live in a file named `interrupt_vector.c`:

    /* Dummy interrupt event handlers and relevant data, can be overridden */
    void  __attribute__((weak, section(".default_hl_handlers")))
    ISR_NAME(struct event_handler_data *d)
    {
    }

    void __attribute__((weak, section(".default_ll_handlers")))
    LL_ISR_NAME(struct event_handler_data *d)
    {
    }

Such handlers are weak, so the user can override them and declare the real irq handlers like this,
for instance (machine kl25z):

    #define IRQ_PORTA             30
    #define IRQ_PORTD             31

    void bathos_int_handler_name(IRQ_PORTA)(struct event_handler_data *d)
    {
        _gpio_irq_handler(PORTA);
    }

    void bathos_int_handler_name(IRQ_PORTD)(struct event_handler_data *d)
    {
         _gpio_irq_handler(PORTD);
    }

Where `bathos_int_handler_name()` is a macro expanding into the right symbol name for a given irq
number.
Note that the user can declare her custom irq handlers without having to relocate the vector table (which
is not always possible) or patching a vector table by hand.

# Tasks

Tasks have always been part of Bathos. Basically a task consists of a function which is
called with a given period. For instance:

    /* This is called with the specified period */
    static void *foo_periodic(void *arg)
    {
        return arg;
    }

    static int foo_init(void *arg)
    {
        /* put init code here */
    }     

    static struct bathos_task __task t_wifi = {
        .name = "foo", .period = 5 * HZ,
        .job = foo_periodic,
        .arg = NULL,
        .init = foo_init,
        .release = 3 *HZ,
    };

In the example above, `foo_init()` is called at boot time. After 3 seconds from boot, calls to `foo_periodic()` are started (every 5 seconds). Note that the `void *` returned by `foo_periodic()` is
passed to `foo_periodic()` as its argument the next time it is called.

From the user's perspective, tasks haven't changed with respect to the original bathos, even though
they have now been implemented using events.


# Pipes and devices

The concept of pipe has been introduced in the new Bathos. A pipe is the interface through which a user
can access an I/O device such as a serial port for instance. The following API is available for pipes:

    /* @n is the name of the device we want to access through a pipe */
    struct bathos_pipe *pipe_open(const char *n, int mode, void *data);
    int pipe_close(struct bathos_pipe *);
    int pipe_read(struct bathos_pipe *, char *buf, int len);
    int pipe_write(struct bathos_pipe *, const char *buf, int len);
    int pipe_ioctl(struct bathos_pipe *, struct bathos_ioctl_data *data);

These are similar to file related calls under Unix, even though there are some differences:

1. `pipe_open()` does not return a file descriptor, but a pointer to a pipe structure.
2. There are no blocking calls in bathos, so `pipe_read()` and `pipe_write()` return error in bathos if
no data or space is available within the device's buffer(s).

To avoid tasks continuously polling for data, some events have been introduced for pipes:

1. `input_ready`: this event is triggered when something can be written into the pipe.
2. `output_ready`: similarly, this is triggered when there's some free space in the pipe.

Since we could have several pipes in a single bathos based program, we want to have different
input/output ready events for each pipe (to avoid all ready handlers be called when only
a specific pipe is actually ready), calls are provided to remap ready events:

    static inline void pipe_remap_input_ready_event(struct bathos_pipe *pipe,
						    const struct event * PROGMEM e)
    {
           ....
    }
    static inline void pipe_remap_output_ready_event(struct bathos_pipe *pipe,
						 const struct event * PROGMEM e)
    {
          ....
    } 

So, for instance:

    declare_event(foo_input_data_ready);


    static void foo_input_data_ready_handler(struct event_handler_data *d)
    {
        struct bathos pipe *p = d->data;
        char buf[16];
        int stat;        

        stat = pipe_read(p, buf, sizeof(buf));
        /* Do something with buf here */
    }


    /* Open a pipe for input */
    p = pipe_open("some_devices_name", BATHOS_MODE_INPUT, data);
    if (!p) {
         /* Handle error here */
    }
    pipe_remap_input_ready_event(p, foo_input_data_ready);
    ....



# Dynamic memory allocation

Dynamic allocation is usually not allowed in deep embedded systems both because
it can lead to memory fragmentation and because bugs in an application can
possibly result in memory leaks and long term memory starvation.

Our modified bathos, though, features an allocator based on the so called
"buddy system" algorithm. Such algorithm wastes some memory, but avoids
fragmentation, and that's the reason why it was chosen. Please have a look
at the linux kernel sources, file `mm/page_alloc.c` for more details.
As a matter of fact, the bathos allocator was derived from the Linux
kernel code, although largely simplified.

The following API is provided for dynamic memory allocation:

    void *bathos_alloc_buffer(int size);
    void bathos_free_buffer(void *addr, int size);

Note that the free function needs the size of the buffer, which is not saved
anywhere inside the allocator (users must remember each allocation's size,
which should be acceptable for a very simple system).

# Reference counted buffer descriptors.

We often deal with buffers made of non contiguous bits and pieces (network
packets and their headers for instance). Furthermore, we want to setup a
reference counting mechanism, so that dynamic buffers' allocation can be
simplified. Those were the requirements behind the buffer descriptor API
(see `include/bathos/buffer.h`).


# Operations on buffers.

# Buffers queues.

# Pipes in async mode.

# Atomic operations.

# Lists.

# Unix implementation details.

