# Payload Execution Control Techniques

A collection of C implementations demonstrating how to prevent duplicate payload execution on Windows using named kernel objects.

## Techniques

| Technique | File | API Used |
|-----------|------|----------|
| Event | `EventControl.c` | `CreateEventW` |
| Mutex | `MutexControl.c` | `CreateMutexW` |
| Semaphore | `SemaphoreControl.c` | `CreateSemaphoreW` |

## How It Works

Each technique creates a named kernel object on first run. If the object already exists (`ERROR_ALREADY_EXISTS`), the payload is already running and execution is skipped.

## Usage

Compile and run any of the files. Launch a second instance to see the duplicate-execution guard in action.

## Disclaimer

For educational purposes only.
