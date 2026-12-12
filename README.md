# Hi, I'm Anikeith

I'm an instrumentation engineer. Give me a transmitter that's reading a little high and the first thing I want to know is whether the process actually changed. Then I'd like to know when we last calibrated it.

That's pretty much what ties my projects together. I work with sensor signals, process control and machine learning. I like being able to change one thing in a simulation and see what happens to the graph.

## A few things you can try

**[LoopBench](https://github.com/anikeithonfire-hue/loopbench)** · [Run the simulator](https://anikeithonfire-hue.github.io/loopbench/), set the integral time to 3 seconds and save a baseline. Now switch off anti-windup. Watch how long the controller output stays at 100 even after the process starts catching up.

**[OrderTrace](https://github.com/anikeithonfire-hue/ordertrace)** · If a motor speeds up, its vibration peaks move. I compared a neural network and logistic regression on simulated signals. The interesting part was how much the results changed when the RPM reading was slightly off.

**[CalLedger](https://github.com/anikeithonfire-hue/cal-ledger)** · A 4–20 mA transmitter can give different readings at the same point depending on whether you approached it from above or below. This SQL project keeps both readings and shows which instruments need another look.

I also have a [CSTR digital twin](https://github.com/anikeithonfire-hue/cstr-digital-twin) where you can inject a fault into a simulated reactor and follow the temperature response.
