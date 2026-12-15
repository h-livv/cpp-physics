# Physics in C++

A single repository for learning C++ by implementing physics simulations from scratch.

> **Status:** Dormant (Dec 2026). Output: archived learning exercises (bouncing ball, 3-body), a 3D N-body solver, and a Boris pusher in a constant magnetic field. Not under active development.

## Projects

| Directory | Topic | Status |
|-----------|-------|--------|
| [`n-body/`](n-body/) | 3D gravitational N-body simulation | Dormant |
| [`accelerator/`](accelerator/) | Charged-particle motion and accelerator beam dynamics | Dormant |
| [`archived/`](archived/) | Earlier exercises: bouncing ball, 3-body problem | Archived |

### 3D Gravitational N-body Simulation

A 3D simulation of particles that interact through mutual gravitational attraction.

![N-body simulation](n-body/n-body.png)

### Particle Accelerator

A particle accelerator simulator. It currently uses the Boris pusher to simulate a charged particle in a uniform magnetic field (E = 0).

![Particle trajectory](accelerator/mag_field.png)

## Reproduce it

Install the Python visualization dependencies from the repository root:
```
python -m pip install pygame-ce PyOpenGL PyOpenGL_accelerate pandas matplotlib
```

N-body:
```
cd n-body
g++ -std=c++17 n-body.cpp -o n-body
./n-body
python animate_n_body.py
```

Accelerator:
```
cd accelerator
g++ -std=c++23 accelerator.cpp -o accelerator
./accelerator
python plot.py path.csv
```
