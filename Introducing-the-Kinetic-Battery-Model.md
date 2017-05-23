A widely accepted solution to estimate the State-of-Charge (SoC) of a battery is the Kinetic Battery Model (KiBaM) [15]. This model considers the battery has two wells of charges. One is the available-charge well and the other is the bound-charge well, as can be seen on Figure.

![](https://github.com/KineticBattery/Powertrace/blob/master/figures/kibam-eps-converted-to-1.png)

The available-charge well supplies electrons to the output load, while the bound-charge well supplies electrons only to the available-charge well. The rate of charge that flows between the two wells is set by k, which is a fixed internal parameter, and also by the difference between h1 and h2. When h1 = 1 the battery is fully charged and when h1 = 0 the battery is fully discharged. Parameter c is a capacity ratio and corresponds to the fraction of the total charge in the battery that is available.


Equation 1 shows how to compute the amount of charge on the available and bound wells, which are denoted by y1 and y2, respectively.


![](https://github.com/KineticBattery/Powertrace/blob/master/figures/kibam_eq.png)

In this equation, k′ is defined as k′ = k/c(1 − c), y1,0 and y2,0 are the amount of available and bound charges, respectively, at t = 0. In addition, the variable y0 is the total charge at time t = 0, given by y0 = y1,0 + y2,0.