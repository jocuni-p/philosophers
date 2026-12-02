# Philosophers

In the "Philosophers" project at 42Barcelona, we learn about concurrent programming and synchronization by solving the classic "Dining Philosophers Problem" using threads and mutexes to manage resource sharing and prevent deadlocks.

<img width="1082" alt="Captura de pantalla 2024-07-24 a las 16 17 17" src="https://github.com/user-attachments/assets/f492fffe-e0e7-4246-b02b-d783b609b56e">

Author: **Joan Cuní** · [@jocuni-p](https://github.com/jocuni-p) (individual project, 2024)

## The problem

A number of philosophers sit around a round table with one fork between each pair. To eat, a philosopher needs both forks: the one on their left and the one on their right. After eating they sleep, then think, then try to eat again. If a philosopher goes longer than `time_to_die` milliseconds without starting a meal, they die and the simulation stops.

The challenge is to keep everyone alive for as long as the timings allow, without **deadlocks** (everyone holding one fork and waiting for the other forever) and without **data races** on shared state.

## Build and run

```bash
cd philo
make
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

- Times are in milliseconds.
- All arguments must be positive integers. The number of philosophers is limited to 250.
- With the optional last argument, the simulation stops once every philosopher has eaten that many times.

Each state change is printed as `timestamp_in_ms philosopher_number action`:

```
$ ./philo 4 310 200 100
2 1 has taken a fork
2 1 has taken a fork
2 1 is eating
2 3 has taken a fork
2 3 has taken a fork
2 3 is eating
202 1 is sleeping
202 3 is sleeping
202 2 has taken a fork
...
312 3 died
```

### Examples

| Command | Expected result |
| --- | --- |
| `./philo 1 800 200 200` | The only philosopher has a single fork and dies after 800 ms. |
| `./philo 5 800 200 200` | Nobody dies; the simulation runs until it is stopped. |
| `./philo 4 410 200 200` | Nobody dies. |
| `./philo 4 310 200 100` | A philosopher dies after about 310 ms. |
| `./philo 5 800 200 200 7` | Everyone eats 7 times and the program ends. |

Invalid input (missing arguments, non-numeric values, zero or out-of-range numbers) is rejected with an error message.

## How it works

**One thread per philosopher, plus a monitor.** Each philosopher runs its eat–sleep–think routine in its own thread (`pthread`). The main thread acts as a monitor: it checks continuously whether any philosopher has exceeded `time_to_die` or whether all of them have eaten the required number of meals, and then raises a shared `finish` flag.

**One mutex per fork.** Forks are an array of mutexes, so only one philosopher can hold a given fork at a time.

**Deadlock prevention through fork ordering.** Even-numbered philosophers take their own fork first and then their neighbour's; odd-numbered philosophers do the opposite. Because not everyone reaches for the same side first, the circular wait that causes a deadlock cannot happen.

**Fair scheduling.**
- All threads wait on a start mutex, so the simulation begins at the same moment for everyone.
- Odd-numbered philosophers start slightly later (`time_to_eat`), so neighbours do not compete for the same fork on the first round.
- With an odd number of philosophers, each one thinks for `2 × time_to_eat − time_to_sleep` before trying again. This leaves room for the others to eat and keeps anyone from starving.

**Shared state protected by mutexes.** The `finish` flag, each philosopher's last meal time, the count of philosophers who have finished their meals and the console output each have their own mutex, accessed through small getter and setter functions. Output is printed under the print mutex and only while the simulation is running, so no messages appear after a death.

**Precise timing.** Instead of one long `usleep`, waits are done in short 100 µs steps that also check the `finish` flag. This keeps timing accurate and lets every thread stop promptly when the simulation ends.

**Single philosopher case.** With only one fork, the philosopher takes it, waits and dies at `time_to_die`, without blocking forever on a second fork.

## Project structure

```
philo/
├── Makefile
├── inc/
│   └── philo.h          # Structures, mutexes and prototypes
└── src/
    ├── main.c
    ├── arg_parsing.c    # Argument validation and limits
    ├── arg_init.c       # Shared data and mutex initialisation
    ├── philo_init.c     # Philosophers and fork order
    ├── philo_start.c    # Thread creation and join
    ├── thread.c         # Philosopher routine (eat, sleep, think)
    ├── philo_eating.c   # Taking forks and eating
    ├── check_finish.c   # Monitor: deaths and completed meals
    ├── pass_time.c      # Precise waiting
    ├── get_time.c       # Timestamps in milliseconds
    ├── getters.c        # Mutex-protected reads
    ├── setters.c        # Mutex-protected writes
    ├── philo_print.c    # Synchronised output
    ├── cleaner.c        # Mutex destruction and memory release
    └── ft_exit.c        # Error handling
```

## Testing

- The cases in the examples table above.
- Data races checked with ThreadSanitizer, compiling with `-g -fsanitize=thread` and running `./philo 5 800 200 200 7`: no warnings.
