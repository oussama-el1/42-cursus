# 42 Common Core: early C projects

A selection of the C projects from the first circles of the 42 Common Core at 1337 (2024–2025). Each one is
written from scratch under the 42 Norm: no external libraries beyond the few system calls the subject
allows, and no memory leaks.

This is not the whole cursus: projects such as the C++ modules and NetPractice are not in this repository,
and the larger projects have their own repositories (listed at the end).

| Project | What it is |
|---|---|
| [`libft`](libft) | My own C standard library: string, memory and character functions, plus linked lists. Used by the later projects. |
| [`printf`](printf) | A reimplementation of `printf`: `%c %s %p %d %i %u %x %X %%`, with the `-0.# +` flags, width and precision. |
| [`get_next_line`](get_next_line) | Reads a file one line at a time with any buffer size, keeping the leftover between calls; the bonus reads several files at once. |
| [`push_swap`](push_swap) | Sorts numbers with two stacks and a limited set of operations, in as few moves as possible, plus a `checker` that verifies a solution. |
| [`minitalk`](minitalk) | A client and server that talk only through UNIX signals (`SIGUSR1` / `SIGUSR2`), sending each message bit by bit, Unicode included. |
| [`so_long`](so_long) | A small 2D game with MiniLibX: collect every item, then reach the exit. |

## Build and try

Each project has its own Makefile (`make`, and `make bonus` where there is one).

```console
$ cd push_swap && make && make bonus
$ ARG="4 67 3 87 23 -5 100 0 42 9"; ./push_swap $ARG | ./checker $ARG
OK
$ ./push_swap $ARG | wc -l
37

$ cd minitalk && make
$ ./server                       # prints its PID
$ ./client <PID> "Hello 👋"       # the server prints the message
```

`so_long` uses the macOS MiniLibX (OpenGL and AppKit), so it builds on macOS only. The other projects build
and run on Linux and macOS.

**Later projects:** [minishell](https://github.com/oussama-el1/minishell),
[philosophers](https://github.com/oussama-el1/philosopher), [cub3D](https://github.com/oussama-el1/Cub3d),
[webserv](https://github.com/oussama-el1/webserver), [Inception](https://github.com/oussama-el1/inception),
and the final project, [Evalune](https://github.com/oussama-el1/Evalune).
