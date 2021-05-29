Our _sampler_ state is given in tagged [phase space](https://en.wikipedia.org/wiki/Phase_space) as triple of time, state and tag `(t, u)`, with `u = (x, θ, m)` for in abstract `location` and `momentum` coordinates `x` and `θ` and a tag, where `x` is a point of the distribution/posterior to sample. 

Trajectories take the form of curves `(t, u(t))` where between events at random times we have a fix tag and deterministic, continuous flow
```
u(t+h) = ξ(u(t), h)
```
for example linear
```
u(t+h) = (x(t) + h*θ(t), θ(t))
```
preserving a reference measure `μ` (typically via Hamiltonian mechanics). 
At event times, state `(x, θ, m)` changes possibly non-deterministically. 

Thus the trajectory can be recovered from a list of events times and starting points of deterministic segments
```
(tᵢ, uᵢ)
```
and can be *replayed* using the flow `ξ`.

## Factorized flow

We assume the state spaces factories into abstract coordinates
```
u = (u[1], ..., u[d])
```
and the flow simplifies to the product
```
ξ(u, h) = (ξ(u[1], h), ..., ξ(u[d], h))
```


