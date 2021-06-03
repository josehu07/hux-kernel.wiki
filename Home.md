Welcome to the Hux kernel wiki!


# Developing A Toy OS Kernel From Scratch

I will document the whole development process of Hux plus everything I reckon important here. This wiki essentially serves as a tutorial on how to develop one's own toy OS kernel from scratch. I will try to keep a balance between theory and practice (implementation), and explain all the important details in a clear way.

If there are any typos/mistakes/errors, please [raise an issue](https://github.com/hgz12345ssdlh/hux-kernel/issues)!


## Table of Contents

- [1. Prerequisite Readings](https://github.com/hgz12345ssdlh/hux-kernel/wiki/01.-Prerequisite-Readings)
- ***Bare Bones***
    - [2. The Very First Skeleton](https://github.com/hgz12345ssdlh/hux-kernel/wiki/02.-The-Very-First-Skeleton)
    - [3. VGA Text Mode Display](https://github.com/hgz12345ssdlh/hux-kernel/wiki/03.-VGA-Text-Mode-Display)
    - [4. Formatted Printing](https://github.com/hgz12345ssdlh/hux-kernel/wiki/04.-Formatted-Printing)
- ***Meaty Skeleton***
    - [5. Debugging & Testing](https://github.com/hgz12345ssdlh/hux-kernel/wiki/05.-Debugging-&-Testing)
    - [6. Global Descriptor Table](https://github.com/hgz12345ssdlh/hux-kernel/wiki/06.-Global-Descriptor-Table)
    - [7. Handling Interrupts](https://github.com/hgz12345ssdlh/hux-kernel/wiki/07.-Handling-Interrupts)
    - [8. External Device Support](https://github.com/hgz12345ssdlh/hux-kernel/wiki/08.-External-Device-Support)
- ***Memory Management*** (Virtualization)
    - [9. Intro to Virtual Memory](https://github.com/hgz12345ssdlh/hux-kernel/wiki/09.-Intro-to-Virtual-Memory)
    - ...
- ***CPU Scheduling*** (Concurrency)
    - ...
- ***Simple File System*** (Persistence)
    - ...


You will need basic operating systems knowledge before reading these dev documents. The [OSTEP](http://pages.cs.wisc.edu/~remzi/OSTEP/) book is a good resource.


Enjoy! 😁
