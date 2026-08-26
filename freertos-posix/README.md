# freertos-posix-lab

Working through FreeRTOS scheduler internals — tasks, priorities, queues, timers, blocking behavior — using the official POSIX simulator port. It runs the real FreeRTOS kernel as a normal Linux process, using threads to stand in for hardware, so the scheduling behavior is genuine even without a physical board.

## Why POSIX simulation

The scheduler logic doesn't care what's underneath it. Learning task priorities and queue behavior here first means fewer variables to debug later when this moves to real hardware — if something breaks, it's the concept, not a wiring mistake.

## What's in here

Notes and modified code as I work through:

- Basic task creation and priority-based scheduling
- Queues as the mechanism for tasks to pass data safely
- Software timers
- Deliberately breaking things — priority inversion, starvation — to see the failure mode, not just read about it

## Running it

Requires the FreeRTOS kernel source and trace recorder as submodules (not vendored in this repo — see notes below on setup).

```bash
make CC=gcc USER_DEMO=BLINKY_DEMO
./build/posix_demo
```

## Log

Running notes on what I tried, what broke, and what I learned. Not a polished writeup — a record.

---

### [24th aug]
Got the base demo building and running. Two tasks communicating over a queue, one software timer. Next: intentionally misconfigure task priorities and observe starvation.
