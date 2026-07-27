 
#******************************************************************************
# Copyright (C) 2017 by Alex Fosdick - University of Colorado
#
# Redistribution, modification or use of this software in source or binary
# forms is permitted as long as the files maintain this copyright. Users are 
# permitted to modify this and use it to learn about the field of embedded
# software. Alex Fosdick and the University of Colorado are not liable for any
# misuse of this material. 
#
#*****************************************************************************

#------------------------------------------------------------------------------
# <Put a Description Here>
#
# Use: make [TARGET] [PLATFORM-OVERRIDES]
#
# Build Targets:
#      <Put a description of the supported targets here>
#
# Platform Overrides:
#      <Put a description of the supported Overrides here
#
#------------------------------------------------------------------------------
# Platform Overrides
PLATFORM = HOST

include sources.mk

TARGET = c1m2.out
 

ifeq ($(PLATFORM),HOST)
CC = gcc
LD = gcc
ARCH_FLAGS =
LINKER_FLAGS = 
else ifeq ($(PLATFORM),MSP432)

CC = arm-none-eabi-gcc
LD = arm-none-eabi-gcc

ARCH_FLAGS = -mcpu=cortex-m4 \
             -mthumb \
             -march=armv7e-m \
             -mfloat-abi=hard \
             -mfpu=fpv4-sp-d16
LINKER_FLAGS = -T msp432p401r.lds \
               --specs=nosys.specs

endif
# Architectures Specific Flags
LINKER_FILE = msp432p401r.lds
CPU = -mcpu=cortex-m4
ARCH = -mthumb -march=armv7e-m -mfloat-abi=hard -mfpu=fpv4-sp-d16
SPECS = --specs=nosys.specs

# Compiler Flags and Defines
LDFLAGS = $(ARCH_FLAGS) $(LINKER_FLAGS)
CFLAGS = -Wall -Werror -g -O0 -std=c99 $(ARCH_FLAGS)
CPPFLAGS = $(INCLUDES) -D$(PLATFORM)

# Compile source files into object files
%.o: %.c
	$(CC) $(CFLAGS) $(CPPFLAGS) -MD -c $< -o $@

# Generate preprocessed output
%.i: %.c
	$(CC) $(CFLAGS) $(CPPFLAGS) -E $< -o $@

# Generate assembly output
%.asm: %.c
	$(CC) $(CFLAGS) $(CPPFLAGS) -S $< -o $@

.PHONY: compile-all
compile-all: $(SOURCES:.c=.o)
.PHONY: build
build: $(TARGET)

$(TARGET): $(SOURCES:.c=.o)
	$(LD) $(LDFLAGS) $^ -o $@

.PHONY: clean
clean:
	rm -f *.o *.d *.i *.asm *.out *.map
# Compile source files into object files
%.o: %.c
	$(CC) $(CFLAGS) $(CPPFLAGS) -MD -c $< -o $@


