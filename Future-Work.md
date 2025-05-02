Some items were incomplete for this project, mainly due to not being able to debug a timing issue that happens during a second update of the DMA buffer. In future work on this project, I would ideally go back through and debug the timing issues using an oscope or logic analyzer (instead of manually trying to figure out what's wrong). This would allow me to debug the issues more easily, and I would be able to properly re-update the DMA buffer to reflect changes during a write() or ioctl() call.

Future work items:
* Debug issues with the timing and DMA/PWM setup
* Finish a text-based interface that the user can use to interact with the device
* Implement different modes for the LEDs, including gradients, multiple color options, and a default rainbow mode

A lot of the tasks in future work that I would want to do seem relatively simple, but they're all blocked under the assumption the driver itself actually works.