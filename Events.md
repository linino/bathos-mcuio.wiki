# Events

This version of bathos is based on events and callbacks (or event handlers). This very common among
simple operating systems designed for low end CPUs. The peculiar thing about bathos is that events are assigned their handler(s) at build time rather than runtime. So in practice there's a table storing information about events and their handlers, but such table lives in flash rather than RAM, which is a very precious resource on small microcontrollers. Another maybe interesting feature is that such table is
built automatically. A user just needs to declare an event and its handler(s) like this:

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
can have multiple handlers in different files of your project) for a given event are invoked on next
main loop, so they never run in interrupt context.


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

Here's how this thing works for the ARM (cortex-m) architecture: `arch-arm/cpu-cortex-m` contains the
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

