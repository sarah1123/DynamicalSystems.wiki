# Flows on the line (without parameters)

## Nonlinear systems

What is the difference between a linear and a nonlinear dynamical system?

Observation: In order for a solution to approach a fixed point (but not reach it), growth needs to decelerate.

It is confusing that we approach fixed points but don't reach them.

If $f'(x)$ is not acceleration, what is a good way to think of it?  

### Logistic example

For the system $\dot x = r x(1-x/K)$ (a logistic model), both $r$ and $\dot x$ are sometimes referred to as a growth rate.  In what way are they both growth rates?

What is a characteristic time scale?

### Plots

To analysis $\dot x = f(x)$, plots of $\frac{dx}{dt}$ vx $x$ are relevant.  How are these different from plots of $x$ vs $t$?

What do we learn from the graph of $f(x)$ vs $x$?



## Linearizing about a fixed point

Consider the 1d system $\dfrac{dx}{dt} = f(x)$.  If $\frac{df}{dx}(x*) = 0$ for $x*$ a fixed point, do we continue Taylor expanding to find the first non-zero term, or take a different approach?

What do we learn about the system from finding $f'(x^*) = 0$?

What is the difference between finding $f'(x*)$ and finding $\ddot f(x*)$?

How does linearization connect to taking a Taylor expansion?

How do you decide which terms are neglected in the Taylor expansion?

What makes linearization useful?

What is the difference between exponential relaxation to an equilibrium and algebraic relaxation?

## Solutions do not oscillate

Given that $\sin x$ is a periodic function, why isn't $\dot x = \sin x$ a 1d system with oscillation?

Can it really be true that there is no $f(x)$ such that $\dot x = f(x)$ has periodic solutions?

What does it mean for the vector-field to be well-defined?  How does that connect to ruling out oscillation in solutions?

How can we be certain that solutions are either monotonically increasing, monotonically decreasing, or constant?


# Bifurcations

# Flows on the circle