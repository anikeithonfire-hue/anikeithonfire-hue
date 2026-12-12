[![Anikeith, instrumentation engineer. LoopBench simulation showing 15.1% overshoot with anti-windup and 51.8% without.](response.svg)](https://anikeithonfire-hue.github.io/loopbench/#windup)

If a transmitter is reading high, my first question is whether the process actually changed. My second is when we last calibrated it.

I'm Anikeith, an instrumentation engineer. I like taking a question like that and building something I can test.

### Try the experiment above

**[Open LoopBench with both curves plotted ↗](https://anikeithonfire-hue.github.io/loopbench/#windup)** · [Source code](https://github.com/anikeithonfire-hue/loopbench)

The controller output has already hit 100%. What happens if the integral term keeps growing? In this simulation, overshoot reaches **51.8%**. Switching on anti-windup brings it down to **15.1%**. Try changing the dead time and see how the gap changes.

### What else I'm working on

| Project | The question behind it | Tools |
| --- | --- | --- |
| [OrderTrace](https://github.com/anikeithonfire-hue/ordertrace) | Can a vibration classifier recognise the same fault when a motor speeds up? I tested what happens when the RPM reading is 8% off. | Python, FFT, neural networks |
| [CalLedger](https://github.com/anikeithonfire-hue/cal-ledger) | A transmitter reads 12.03 mA on the way up and 12.02 mA on the way down. What gets lost if I store only the average? | SQLite, Python |
| [CSTR digital twin](https://github.com/anikeithonfire-hue/cstr-digital-twin) | If cooling changes in a simulated reactor, how does the temperature respond? You can inject a fault and watch it happen. | Python, PID, Kalman filtering |
