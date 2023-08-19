# 2429's Codebase

2429's code, like all other team's code, is built around the `wpilib` library, which is a library written by the WPI university specifically for FRC. Unlike many other teams, though, we use Python.

One of the most important and central features of our codebase is its command-based nature. Command-based programming is a way of programming that makes our code very modular and easy to add new features to. Essentially, it lets us write commands that we can bind to other events, so that when something happens (e.g. a button press), the command is automatically run. The libraries we use for command-based programming also keep track of which commands are using which subsystems of the robot at any given time,  so we don't do two conflicting things on a subsystem at once. We use the `commands2` library, provided by `wpilib`, to write commands.

To make something happen on a button press without command-based programming, we'd have to constantly check whether a button is pressed, whether the subsystem(s) that we want to use are available, and we'd have to continously keep track of everything we're doing with a bunch of attributes and variables. With command-based progamming, however, you write one line:
```
my_button.whenPressed(MyCommand())
```
and everything is taken care of. The command runs if it can, and it does everything in a relatively contained manner. Therefore, we can also easily write and test new commands without worrying about breaking anything else, or our code being broken by anything else.

## Subsystems
---
Subsystems are the basic unit of robot organization in command-based programming. A subsystem is a class that inherits the `commands.SubsystemBase` class. Subsystems contain all the objects used to interface with the robot's hardware in attributes. They also contain methods so that commands can use the hardware. For example, a subsystem representing a drivetrain might have `left_motor` and `right_motor` attributes that interface with the motors themselves, and it might also have a `drive_forward` method that drives the robot using the `left_motor` and `right_motor` attributes. With subsystems, code is much more organized and reflective of the physical robot, making it overall much nicer.

Other classes, such as commands, should **only** use methods of subsystems, **never** their attributes. Otherwise, you'll need to change all those other classes whenever you change the subsystem's attributes.

## Commands
---
Unsurprisingly, commands are an essential component of command-based programming. A command is a class that performs some action on the robot. Our commands are subclasses of the `commands2.CommandBase` class, which is provided by wpilib. To run a command, we create an instance of its class, then pass the instance to some method provided by `commands2`, which handles everything and runs the command for us.
```python
my_command = MyCommand() # create an instance of MyCommand with the constructor then save it in the my_command variable
commands2.commandScheduler.getInstance().schedule(my_command) # pass the instance to the command scheduler's method
```
Instead of saving the command in a variable, we usually just create the instance inside the method call, which gives the same results in one line:
```python
commands2.commandScheduler.getInstance().schedule(MyCommand())
```

A command usually overrides several methods from the `commands2.commandBase` class. These methods are called by the command scheduler in different ways and have different purposes. When writing a command, we usually override these methods:

- `initialize()`: Called when the command is first scheduled.
- `execute()`:  Called every cycle until the command is finished, as indicated by `isFinished()`
- `end()`: Called when the command finishes.
- `isFinished()`: Called every cycle and returns a boolean, which indicates to the scheduler whether the command is finished or not.

Each of these methods are useful for different tasks. For example, if we wrote a command to shoot a ball with flywheels, we could set the flywheel's desired speed in `initialize()`, aim the robot while `execute()` is being called, and have `isFinished()` return `True` if we're aimed at our target. Then, once we're aimed, the scheduler will call `end()`, which could push the ball into the flywheels.

We have a command template that you should use when writing a new command. It's located in [robot/main/commands/\_command_template.py.](https://github.com/aesatchien/FRC2429_2023/tree/main/robot/commands/_command_template.py) Notice that a Drive subsystem is passed to its constructor. You should pass subsystems as parameters of the constructor, like in the template, and not access them as attributes of `robotcontainer`.

For more information on command-based programming, see the [official wpilib documentation.](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)

## `robotcontainer`
---

You may have noticed a big class called `robotcontainer`, which gets instantiated right when the robot boots up. `robotcontainer` has two main purposes:
1. To act as a utility that all other classes can use, containing everything that those programs would need (for example, subsystems are stored as attributes of `robotcontainer`, and `robotcontainer` keeps track of the time elapsed since the robot was last enabled)
2. To construct all objects that need to be constructed, and bind all commands to their triggers on robot startup.
In other words, it acts a like a constants file, but for objects and methods.

| ℹ️  Note: The rule against accessing attributes holds for `robotcontainer`. We didn't follow this rule fully in 2023, but you should. |
|--------------------------------------------------------------------------------------------------------------------------------------------|
