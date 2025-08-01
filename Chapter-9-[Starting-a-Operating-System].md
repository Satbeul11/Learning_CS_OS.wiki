# operating system
An operating system (OS) is [system software](https://en.wikipedia.org/wiki/System_software) that manages [computer hardware](https://en.wikipedia.org/wiki/Computer_hardware) and [software](https://en.wikipedia.org/wiki/Software) resources, and provides common [services](https://en.wikipedia.org/wiki/Daemon_(computing)) for [computer programs](https://en.wikipedia.org/wiki/Computer_program).
An operating system is difficult to define,[[6]](https://en.wikipedia.org/wiki/Operating_system#cite_note-FOOTNOTETanenbaumBos20234-6) but has been called "the [layer of software](https://en.wikipedia.org/wiki/Abstraction_layer) that manages a computer's resources for its users and their [applications](https://en.wikipedia.org/wiki/Application_software)"
Operating systems include the software that is always running, called a [kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system))—but can include other software as well.
​
# kernel space
Kernel space is strictly reserved for running a privileged [operating system kernel](https://en.wikipedia.org/wiki/Operating_system_kernel), kernel extensions, and most [device drivers](https://en.wikipedia.org/wiki/Device_driver).

# user space
user space is the memory area where [application software](https://en.wikipedia.org/wiki/Application_software) and some drivers execute, typically with one address space per process.

# application software
Application [software](https://en.wikipedia.org/wiki/Software) is any [computer program](https://en.wikipedia.org/wiki/Computer_program) that is intended for [end-user](https://en.wikipedia.org/wiki/End-user) use – not [operating](https://en.wikipedia.org/wiki/Computer_operator), [administering](https://en.wikipedia.org/wiki/System_administration) or [programming](https://en.wikipedia.org/wiki/Computer_programming) the computer. An application (app, application program, software application) is any program that can be categorized as application software.[[1]](https://en.wikipedia.org/wiki/Application_software#cite_note-1)[[2]](https://en.wikipedia.org/wiki/Application_software#cite_note-rfc4949-2) Common types of applications include [word processor](https://en.wikipedia.org/wiki/Word_processor), [media player](https://en.wikipedia.org/wiki/Media_player_(software)) and [accounting software](https://en.wikipedia.org/wiki/Accounting_software).

​# kernel
A kernel is a [computer program](https://en.wikipedia.org/wiki/Computer_program) at the core of a [computer](https://en.wikipedia.org/wiki/Computer)'s [operating system](https://en.wikipedia.org/wiki/Operating_system) that always has complete control over everything in the system. The kernel is also responsible for preventing and mitigating conflicts between different processes.[[1]](https://en.wikipedia.org/wiki/Kernel_(operating_system)#cite_note-Linfo-1) It is the portion of the operating system code that is always resident in [memory](https://en.wikipedia.org/wiki/Computer_memory)[[2]](https://en.wikipedia.org/wiki/Kernel_(operating_system)#cite_note-2) and facilitates interactions between hardware and software components. A full kernel controls all hardware resources (e.g. I/O, memory, cryptography) via [device drivers](https://en.wikipedia.org/wiki/Device_driver), arbitrates conflicts between processes concerning such resources, and optimizes the use of common resources, such as [CPU](https://en.wikipedia.org/wiki/Central_processing_unit), [cache](https://en.wikipedia.org/wiki/Cache_(computing)), file systems, and network sockets.

# UI:User Interface
In the [industrial design](https://en.wikipedia.org/wiki/Industrial_design) field of [human–computer interaction](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction), a user interface (UI) is the space where interactions between humans and machines occur. The goal of this interaction is to allow effective operation and control of the machine from the human end, while the machine simultaneously feeds back information that aids the operators' [decision-making](https://en.wikipedia.org/wiki/Decision-making) process. Examples of this broad concept of user interfaces include the interactive aspects of computer [operating systems](https://en.wikipedia.org/wiki/Operating_system), hand [tools](https://en.wikipedia.org/wiki/Tool), [heavy machinery](https://en.wikipedia.org/wiki/Heavy_machinery) operator controls and [process](https://en.wikipedia.org/wiki/Unit_operation) controls. The design considerations applicable when creating user interfaces are related to, or involve such disciplines as, [ergonomics](https://en.wikipedia.org/wiki/Ergonomics) and [psychology](https://en.wikipedia.org/wiki/Psychology).

# GUI:Graphical User Interface
A graphical user interface, or GUI[[a]](https://en.wikipedia.org/wiki/Graphical_user_interface#cite_note-4), is a form of [user interface](https://en.wikipedia.org/wiki/User_interface) that allows [users](https://en.wikipedia.org/wiki/User_(computing)) to [interact with electronic devices](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction) through [graphical](https://en.wikipedia.org/wiki/Graphics) [icons](https://en.wikipedia.org/wiki/Icon_(computing)) and visual indicators such as [secondary notation](https://en.wikipedia.org/wiki/Secondary_notation). In many applications, GUIs are used instead of [text-based UIs](https://en.wikipedia.org/wiki/Text-based_user_interface), which are based on typed command labels or text navigation.

# CLI:Command Line Interface
A command-line interface (CLI), sometimes called a command-line shell,[[1]](https://en.wikipedia.org/wiki/Command-line_interface#cite_note-1)[[2]](https://en.wikipedia.org/wiki/Command-line_interface#cite_note-2) is a means of interacting with [software](https://en.wikipedia.org/wiki/Software) via [commands](https://en.wikipedia.org/wiki/Command_(computing)) – each formatted as a line of text.

# dual mode
An error in one program can adversely affect many processes, it might modify data of another program or also can affect the operating system. For example, if a process stuck in the infinite loop then this infinite loop could affect the correct operation of other processes. So to ensure the proper execution of the operating system, there are two modes of operation: 

- https://www.geeksforgeeks.org/operating-systems/dual-mode-operations-os/

# user mode
When the computer system is run by user applications like creating a text document or using any application program, then the system is in user mode. When the user application requests for a service from the operating system or an interrupt occurs or [system call](https://www.geeksforgeeks.org/operating-systems/introduction-of-system-call/), then there will be a transition from user to kernel mode to fulfill the requests.

- https://www.geeksforgeeks.org/operating-systems/dual-mode-operations-os/

# kernel mode
When the system boots, the hardware starts in kernel mode and when the operating system is loaded, it starts user application in user mode. To provide protection to the hardware, we have privileged instructions which execute only in kernel mode. If the user attempts to run privileged instruction in user mode then it will treat instruction as illegal and traps to OS. Some of the privileged instructions are:

Handling Interrupts
To switch from user mode to kernel mode.
Input-Output management.

- https://www.geeksforgeeks.org/operating-systems/dual-mode-operations-os/

# system call
A system call is a programmatic way in which a computer program requests a service from the kernel of the operating system on which it is executed. A system call is a way for programs to interact with the operating system. A computer program makes a system call when it requests the operating system's kernel. System call provides the services of the operating system to the user programs via the Application Program Interface(API). System calls are the only entry points into the kernel system and are executed in kernel mode.

- https://www.geeksforgeeks.org/operating-systems/introduction-of-system-call/

# process
A process is a program in execution. For example, when we write a program in C or C++ and compile it, the compiler creates binary code. The original code and binary code are both programs. When we actually run the binary code, it becomes a process.

A process is an 'active' entity instead of a program, which is considered a 'passive' entity.
A single program can create many processes when run multiple times; for example, when we open a .exe or binary file multiple times, multiple instances begin (multiple processes are created)

- https://www.geeksforgeeks.org/operating-systems/process-in-operating-system/

# file system
A file system is a method an operating system uses to store, organize, and manage files and directories on a storage device.

- https://www.geeksforgeeks.org/operating-systems/file-systems-in-operating-system