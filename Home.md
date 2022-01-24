# Welcome to the OppyJr wiki!

This is a short overview of how to take advantage of action queuing when integrating the code into your own project. 

# How the code works 

The Queue uses timing functions to control the motors based on frame time accumulation, which does not interrupt program execution like the `delay()` function. This has the advantage of allowing the user to read sensor values, or make decisions even while a timed function is being run. It also allows the user to execute actions sequentially, as well as change and add to the list in real time. 

The program stores instructions using the type `Action`. Actions are stored as a struct with an integer ID number and a list of floating point parameters. The ID determines how the action is interpreted during execution.

**Example 1:**


`DRIVE(255,255,1000)` means to drive with both left and right motors at full for 1000 milliseconds (1 second).


**Example 2:**

`DRIVE_T(0,255,0,-255,1000)` means to smoothly transition motor strength over the course of 1000 milliseconds from 0 to 255 and -255 on the left and right motors respectively. Negative values are interpreted as a reversal of motor direction

# Setting up the Queue

The list of actions to execute is stored in the `Queue` class. You can declare it as follows:

`Queue queueName{};`


where the curly braces invoke the default (empty) constructor.
This will initialize the queue with `EMPTY()` actions. To execute an action, you must first add them in code.

You MUST configure your program loop as follows:
```
void loop()
{
	queueName.startFrame();
	
        //code goes in between these statements
        
	queueName.endFrame();
}
```
where `queueName` is the name of your queue. All code must fall in between startFrame and endFrame to maintain timing accuracy.