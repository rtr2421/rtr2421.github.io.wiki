## Convenience functions

https://docs.wpilib.org/en/stable/docs/software/commandbased/convenience-features.html

`InstantCommand` runs once and exits, `RunCommand` runs the block continuously until stopped. The ways it gets stopped is if you annotate it with `withTimeout`, `withInterrupt`, or if another command uses the same subsystem.

e.g.
```Java
new RunCommand(climber::raise, climber).withInterrupt(climber::atTop)
```
will continually call `climber.raise` until either something else uses `climber`, or `climber.atTop` returns true.