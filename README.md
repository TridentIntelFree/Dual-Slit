# Split-Step Fourier Quantum Propagator

A self-contained, browser-based solver for the **2D time-dependent Schrödinger equation**, running a live double-slit experiment. The interference pattern is integrated from the dynamics, not drawn. Single HTML file, no build step, no dependencies beyond a web font.

```
iħ ∂ψ/∂t = [ −(ħ²/2m)∇² + V(x,y) ] ψ
```

Natural units throughout: ħ = m = 1.

-----

## What it actually does

A Gaussian wavepacket is launched from the left with momentum k₀ in the +x direction. It strikes a potential wall containing two apertures, diffracts through both, and the transmitted amplitude self-interferes. Probability flux reaching the right boundary is absorbed and binned by row — that accumulated histogram is the fringe pattern you watch build up in gold.

The complex field is rendered by **domain coloring**:

- **Hue** = arg ψ (the phase)
- **Brightness** = |ψ|² (the probability density)

So the moving color bands are literal de Broglie wavefronts. Their spacing is λ = 2π/k₀.

-----

## The method

Time stepping uses **symmetric Strang splitting** of the evolution operator. For one step of size dt:

```
ψ → e^(−iV·dt/2) · ℱ⁻¹ [ e^(−ik²·dt/2) · ℱ[ e^(−iV·dt/2) ψ ] ]
```

1. Half-step of the potential phase (cheap, diagonal in position space).
1. Forward 2D FFT into momentum space.
1. Full-step of the kinetic phase (diagonal in momentum space — this is the whole reason to go spectral).
1. Inverse 2D FFT back to position space.
1. Half-step of the potential phase.

Properties that matter:

- **Unitary.** Every factor is a pure phase, so the L² norm is preserved exactly. Probability is conserved to machine precision — this is the headline diagnostic.
- **Second-order accurate in time** (the symmetric split cancels the leading commutator error).
- **Spectrally accurate in space.** The Laplacian is evaluated exactly on the grid via the FFT, not by finite differences.
- **Unconditionally stable.** No CFL-style step-size limit; dt is bounded only by accuracy (phase per step should stay below ~π).

The FFT is a hand-rolled iterative radix-2 Cooley–Tukey routine. A 2D transform is N row transforms followed by N column transforms. At N = 128 the loop runs ~512 length-128 FFTs per simulation step.

-----

## Running it

Open `schrodinger-double-slit.html` in any modern browser. That’s it — desktop or phone. The font loads from Google Fonts; if you’re offline the layout still works, it just falls back to a default monospace.

It runs at 128×128 specifically so it stays smooth on a phone.

-----

## Controls

|Control                 |Effect                                                                                  |
|------------------------|----------------------------------------------------------------------------------------|
|**Slit separation d**   |Distance between the two apertures. Larger d → finer fringes (spacing ∝ λ/d).           |
|**Incident momentum k₀**|Speed/wavelength of the packet. Larger k₀ → shorter λ → tighter phase bands and fringes.|
|**Steps / frame**       |Integration steps per animation frame. Higher = faster evolution, more compute.         |
|**Pause / Resume**      |Freeze or continue.                                                                     |
|**Reset**               |Rebuild the potential and re-launch the packet (apply after moving a slider).           |

-----

## Reading the diagnostics

|Readout                       |Meaning                                                                                                                |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------|
|**Total prob. (box + screen)**|The conserved invariant. ∫|ψ|² inside the box plus everything the boundaries have absorbed. Sits pinned at `1.0000000`.|
|**In box ∫|ψ|²**              |Probability still inside the simulation domain. Decreases as the packet exits.                                         |
|**Detected at screen**        |Probability absorbed at the right boundary — the detection budget that builds the fringes.                             |
|**Sim time t**                |Elapsed simulation time in natural units.                                                                              |
|**FFTs / frame**              |Transform count, scales with steps/frame.                                                                              |
|**de Broglie λ**              |2π/k₀ — the wavelength setting the fringe scale.                                                                       |
|**⟨T⟩ kinetic**               |Expectation of kinetic energy, computed in momentum space (refreshed periodically).                                    |

-----

## Verifying it’s honest

The point of the build is that it withstands scrutiny:

1. **Watch the invariant.** Total probability holds at `1.0000000`. Strang splitting is provably unitary, so drift in that figure would expose a bug in the integrator. There is none.
1. **Check the wavelength.** Increase k₀ and confirm the colored phase bands tighten as 2π/k₀.
1. **Check the diffraction law.** Widen d and confirm the fringes get finer, consistent with angular spacing λ/d.
1. **Watch dispersion.** A free Gaussian spreads in real time; the packet visibly broadens as it travels — correct quantum behavior, not a fixed sprite.

-----

## Honest caveats

- **The right boundary is an absorbing layer**, not a perfect detector. It’s a smooth cos² mask that damps the wavefunction near the edges to prevent FFT wraparound. Absorbed probability is tracked separately, which is why the conserved quantity is *box + screen*, not the box alone.
- **The geometry is near-field.** The box is finite, so this is Fresnel rather than strict Fraunhofer diffraction. The fringe spacing follows λ/d qualitatively; it is not a textbook far-field calculation.
- **Resolution is modest** (128×128) to stay real-time on mobile. Sharp features in the potential are softened at the grid scale.

-----

## Parameters (edit in the script if you want)

|Name   |Default|Note                        |
|-------|-------|----------------------------|
|`N`    |128    |grid points per axis        |
|`L`    |40     |box size (natural units)    |
|`dt`   |0.02   |time step                   |
|`sigma`|2.6    |initial packet width        |
|`wallV`|320    |potential height of the wall|
|`slitW`|1.3    |aperture width of each slit |

-----

## License

Public domain. Do whatever you like with it.
