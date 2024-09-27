## `decoder`

> Decodes the signals received from the client into characters:  
This function processes incoming `SIGUSR1` and `SIGUSR2` signals and reconstructs the original character sent by the client bit by bit.

#### Original Function:
| **Library**    | `<signal.h>`, `<unistd.h>`                                                                                  |
|:---------------|:-----------------------------------------------------------------------------------------------------------|
| **Signature**  | `void decoder(int sig);`                                                                                    |
| **Parameters** | `sig`: The signal received, either `SIGUSR1` (representing a binary 1) or `SIGUSR2` (representing a binary 0).|
| **Return**     | None                                                                                                        |

#### **Usage Example:**

```c
signal(SIGUSR1, decoder); // Sets up the signal handler for SIGUSR1
signal(SIGUSR2, decoder); // Sets up the signal handler for SIGUSR2
```

#### **Specifics:**

> - `SIGUSR1` sets the corresponding bit in the character using a bitwise OR operation (`|`).
> - The bits are accumulated in `c` as the signals are received. Once 8 bits (1 byte) are received, the complete character is reconstructed.
> - The function prints the character to the standard output once the full 8 bits are received.
> - When the server receives a SIGUSR1 signal, it treats it as a binary 1 and shifts the bit into the correct position in the char.
> - SIGUSR2 is treated as a binary 0, and no bit is set.
> - The function accumulates 8 bits to form a full character. Once the full character is received (i.e., 8 signals), it is printed using the write function.
> - The bin counter keeps track of the number of bits received, and it resets after 8 bits (one full character).

<p align="center">
<a href="https://github.com/pin3dev/42_Minitalk/wiki/client"> Previous ⬅️ </a>• 
<a href="#"> Top ⬆️ </a>  
</p>