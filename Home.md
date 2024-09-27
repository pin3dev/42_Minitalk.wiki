# Documentation

This project is part of the 42 curriculum and focuses on inter-process communication (IPC) using UNIX signals. The goal of this project is to implement a simple data exchange program between a client and a server using only `SIGUSR1` and `SIGUSR2` signals. The client sends a message, and the server receives and decodes it. 

## Directory Tree 

<pre>
/minitalk
│
├── /inc
│   └── minitalk.h
│
├── /src
│   ├── client.c
│   └── server.c
│
└── Makefile
</pre>

> `/inc`: This directory contains the project header file.  
> `/src`: This directory contains the source code files for both the client and server.  

## Logical Groups

|**Client**|**Server**|**Utils**|**Includes**|
|:---------:|:--------:|:-------:|:---------:|
| `encoder` | `decoder` | `ckargs` | `ft_atoi`, `ft_printf`|


### Client Functions  
- The **Client** section focuses on the functionality for sending a message from the client to the server. 

### Server Functions  
- The **Server** section covers the logic for receiving and interpreting the signals sent by the client. 

### Utility Functions  
- Helper functions to support the main communication process.

### Includes Functions  
- Helper functions from **libft.a** and **libftprintf.a** libraries, to support the main communication process.

<p align="center">
<a href="https://github.com/pin3dev/42_Minitalk/wiki/client">Next ➡️</a>
</p> 