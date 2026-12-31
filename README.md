# Antenna Modeling
Simplified modeling of 7 ham radio antennas

**Website:** https://nf7z.net/amateur-radio-antennas/  
**Live Models Path:** `nf7z.net/antenna-models/<antenna-name>/`  

## Project Purpose & Scope

### In Scope (Goals)
- **Educational Intuition First:** Teach general RF propagation and radiation principles visually so amateur radio operators immediately grasp *why* an antenna behaves the way it does (e.g., NVIS at low heights, takeoff angle dropping as height rises, collinear stacking flattening the horizon doughnut).
- **Interactive 3D Exploration:** Smooth, rotatable 3D radiation pattern in **Three.js (v0.147.0 + OrbitControls)** paired with the stick-figure antenna geometry overlaid inside the translucent propagation lobe.
- **Rust/WASM Hybrid Engine:** Use Rust compiled to WebAssembly (`wasm-pack build --target web`) inside static HTML/JS/WASM assets, representing antennas as simple parametric wire geometries rather than bespoke equations per antenna. Use fast image-method / reflection-coefficient approximations for smooth 60 FPS dragging.
- **Static Hosting Compatibility:** Zero backend required; compiles to static HTML/JS/WASM assets deployed per-antenna folder on `nf7z.net`.

### Out of Scope (Non-Goals)
- No granular CAD or custom wire editor (no arbitrary coordinates, loading coils, masts/trees, or wire gauge/insulation velocity factors).
- No precision cut-to-length blueprints or SWR optimization suites.
- No real-time Sommerfeld-Norton integral solving during slider drags.
- No complex soil conductivity (S/m) / dielectric constant tables.

### Antenna Roster & Per-Antenna Variables

| Antenna | Variables | Notes / Azimuth Pattern | ARRL Book (21st Ed.) |
| :--- | :--- | :--- | :--- |
| **Half-Wave Dipole** | Height | Flat-top horizontal wire; figure-8 at $0.5\lambda+$, NVIS bubble below $0.25\lambda$. Omit angle slider. Show Total Antenna Length. *(COMPLETE)* | Ch. 2 & Ch. 6 |
| **Inverted V** | Height, Apex angle (`90°–180°`, step `10°`) | Single center mast; drooping legs soften figure-8 nulls and lower impedance toward $50\,\Omega$. *(NEXT)* | Ch. 6 |
| **End-Fed Half-Wave (EFHW)** | Height, Harmonic (`1st–4th`) | Figure-8 on fundamental, multi-lobed cloverleaf on higher harmonics. | Ch. 13 |
| **Quarter-Wave Vertical** | Ground type (`poor / avg / saltwater / radials`; if radials: `4–36`, step `2`) | Only antenna with ground-type radio buttons. Uniform $360^\circ$ circle in azimuth. | Ch. 3 & Ch. 6 |
| **Collinear Vertical** | Number of segments (`1–5`) | Uniform $360^\circ$ circle; stacking squashes vertical doughnut toward horizon. | Ch. 8 & Ch. 18 |
| **Yagi-Uda Beam** | Height, Number of elements (`1–5`) | Directional forward main lobe with rear rejection. Add **Front-to-Back (F/B) Ratio (dB)**. | Ch. 11 |
| **Full-Wave Loop** | Height, Orientation (`N, S, E, W, NW, NE, SW, SE`) | $1\lambda$ perimeter

### "Go Deeper" Companion Software & References
- **EZNEC Pro+ v7.0** (`eznec.com`) — free desktop standard.
- **4nec2** (`qsl.net/4nec2/`) — free Windows NEC-2 modeler/optimizer.
- **MMANA-GAL Basic** (`gal-ana.de/basicmm/en/`) — lightweight beginner tool.
- **ARRL Antenna Book (21st Edition PDF):** `https://qsl.net/w/wb4bxw/books/ARRL_Antenna_Book_21st_Edition.pdf`
- **Model Exchange Format:** Standard plain-text `.nec` card deck (`GW`, `GE`, `GN`, `EX`, `FR`, `EN`) works between EZNEC Pro+ and 4nec2 (and 4nec2 can natively open `.ez` files).

