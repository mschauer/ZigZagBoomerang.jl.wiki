Our _sampler_ state is given in tagged [phase space](https://en.wikipedia.org/wiki/Phase_space) as triple of time, state and tag `(t, u)`, with `u = (x, θ, m)` for in abstract `location` and `momentum` coordinates `x` and `θ` and a tag, where `x` is a point of the distribution/posterior to sample. 

Trajectories take the form of curves `(t, u(t), m(t))` where between events at random times we have a fix tag and deterministic, continuous flow
```
(t + h, u(t+h)) = ξ(u(t), h)
```
preserving a reference measure `μ`. 
At event times, state `(x, θ, m)` changes possibly non-deterministically. 

Thus the trajectory can be recovered from a list of events times and starting points of deterministic segments
```
(t, u)
```
and *replayed* using the flow.


