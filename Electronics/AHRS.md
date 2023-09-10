## Drift Tests

Tested the AHRS locally on land and noticed drift.

After calibration, there was only minor drift when the AHRS was stationary, but after moving it gained a drift in the direction it was moved.

#### 9/10/2023
tested AHRS to determine how/why the output drifts as the sensor moves:

found that when the AHRS moves on an axis of rotation that is a foot~ish away, the values drift around a speed of 1 degree per second, whereas when the sensor moves on an axis of rotation at the center of the device, the values drift at a much slower speed and tamper off to a consistent value after ~5 seconds.

quick googling found that temperature can affect drifting ([link](https://www.reddit.com/r/stratux/comments/aen2wv/ahrs_drifts_continuously/)). Personal testing found that when the sensor is heated, the values marginally drift less, but not by a significant amount compared to room temperature.

may also need to reset angles of mounting ([link](https://manualzz.com/doc/7214594/ahrs-m2--m2-m-user-s-manual))

glacier navigation study using AHRS: [link](https://www.sciencedirect.com/science/article/pii/S0165232X15002852)

one article said that accelerometers and gyroscopes were too variable, so they used AHRS to minimize drifting, which is ironic given our issue: [link](https://arxiv.org/ftp/arxiv/papers/1810/1810.00189.pdf)
