## Sampler state

Our _sampler_ state is given in time-lifted [phase space](https://en.wikipedia.org/wiki/Phase_space) as pair of time and state  `(t, u)`, with `u = (x, θ, m)` for in abstract `location` and `momentum` coordinates `x` and `θ` and possibly a discrete tag, where `x` is a point of the distribution/posterior to sample. 

Trajectories take the form of curves `(t, u(t))` where between events at random times we have a fix tag and deterministic, continuous flow
```
u(t+h) = χ(u(t), t, t+h)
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

## Lazy factorized flow

We assume the state spaces factories into abstract coordinates
```
u = (u[1], ..., u[d])
```
and the flow simplifies to the product
```
χ(u, t+h) = (χ(u[1], t, t+h), ..., χ(u[d], t, t+h))
```
so `u(t+h)[i]` can be recovered from `u(t)[i]` alone between events.


We employ an *lazy* equivalent internal representation of
```
(τ, (t[1], ..., t[d]), (u[1], ..., u[d])
```
where `τ` is a global time and `u` is a vector of past positions at times `t`.

The current position in coordinate `i` is thus `χ(u[i], t[i], τ)`, and is updated on demand.

The trajectory can be recovered from a list of events times and starting points of deterministic segments
```
(τ, I, ((tᵢ, uᵢ) for i in I))
```
where by convention `u[j] = χ(u₋₁[j], t₋₁[j], τ₋)` for `j ∉ I` is implied by the flow and previously known locations `t₋₁[j], u₋₁[j]`.

## 

