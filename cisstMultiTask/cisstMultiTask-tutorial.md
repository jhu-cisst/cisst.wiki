# Introduction

In this tutorial we will create two simple components.  The first component is a `counter`.  It's main function is to periodically increment an internal counter.  When the counter overflows it should send an event.  One should be able to query the current value and set the increment.  If the user picks an incorrect value for the increment, the counter component will throw an event with an informative message.

The second component `user` is used to interact with the `counter`.  For this example, we rely on actual user inputs using the keyboard.

The latest version of the code for this tutorial can be compiled along the *cisst* using the CMake options `CISST_BUILD_EXAMPLES` and `CISST_cisstMultiTask_EXAMPLES`.  The code itself can be found in [`cisst/cisstMultiTask/examples/tutorial`](/jhu-cisst/cisst/tree/master/cisstMultiTask/examples/tutorial)

# Counter component

## Periodic task

## State table

maybe add user defined state table for increment and add GetIncrement.

## Commands

explain thread safety for read using state table and `ProcessQueuedCommands`

## Events

explain two types of events, multiple observers and `ProcessQueuedEvents`

# User component

## Functions

explain not that not all commands in provided need a function in required.  functions in required can be optional.

## Event handlers

# Connecting components

add, connect, set state and wait
