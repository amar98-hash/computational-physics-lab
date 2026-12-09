# Fieldnotes — Computational Physics Laboratory

A zero-dependency, responsive, static portfolio prototype for Amar Dadel. Open `index.html` in a modern browser. No build step, package manager, account, or backend is required.

## Deploy to Render

1. Create a GitHub repository and commit `index.html` and `README.md` at its root.
2. In Render, select New > Static Site and connect the repository.
3. Leave the build command empty (or use `echo 'Static site'` if required). Set Publish Directory to `.`.
4. Deploy; use the generated onrender.com address or configure a custom domain.

## Current experiments

- Real tesseral spherical harmonics: associated Legendre recurrence, positive/negative orders using cosine/sine, normalized absolute radial amplitude, colored by sign. Drag/orbit/zoom. The mesh is painter-sorted and rendered in Canvas 2D; it is not a WebGL renderer. Overall spherical harmonic normalization is omitted because the radius is rescaled to maximum magnitude for display.
- Circular harmonics: signed angular standing/rotating mode displayed with radius |cos(nθ − ωt)| and sign color.
- Planar rotor: fixed timestep semi-implicit Euler integration for I dω/dt = τ − bω, I=0.8 kg m², b=0.5 N m s/rad. Constant torque until adjusted; no gravity term. Angular velocity history shown.
- Two-source wave interference: analytic equal-amplitude scalar field, not a finite-difference wave solver. Wavelength in arbitrary units; no geometric attenuation.

## Future architecture

Keep the homepage independent of remote computing. As the experiments become larger, separate the simulation modules, introduce TypeScript/Web Workers for CPU tasks, WebGL or WebGPU for graphics and parallel computation, and use C++/Rust WebAssembly for numerical kernels when appropriate. For authenticated remote runs, use a FastAPI job submission/status/results API, bounded parameter validation, queue workers and durable object storage. Heavy runs can execute on a permitted HPC cluster or GPU instance; publish precomputed snapshots, diagnostics, metadata and small interactive viewers on the static site. Do not expose a public unrestricted execution endpoint. Test numerical solvers for convergence and conservation before presenting research results.

No external links, credentials, domain, cloud resources or GitHub repository have been provisioned. All research roadmap items are proposed, not completed work.
