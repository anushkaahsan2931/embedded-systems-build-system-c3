# Embedded Systems Build System and Memory Analysis (C)

## Overview
This project implements an embedded systems build workflow using C and Makefiles.

The project demonstrates:
- C compilation and linking
- Makefile automation
- Platform-specific build configuration
- Memory manipulation functions
- Embedded software development workflow

## Technologies
- C
- GNU Make
- GCC
- ARM Embedded Toolchain
- MSP432 Platform Concepts

## Build Targets

HOST build:

```bash
make build PLATFORM=HOST

The project successfully compiles and executes on the HOST platform.

Project Structure
src/
 ├── main.c
 ├── memory.c
 ├── Makefile
 └── sources.mk

include/
 └── platform headers
Learning Outcomes

Through this project I practiced:

Writing and debugging Makefiles
Understanding compilation stages
Managing source files and dependencies
Working with embedded C development workflows
