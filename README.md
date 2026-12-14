# 3D Fruit Ninja Simulation

A Universal Robots UR10e arm, simulated in [MuJoCo](https://mujoco.org/), intercepts fruit (spheres) thrown at it from different directions.

The notebook plans a joint-torque trajectory with inverse kinematics and a velocity PD controller with inverse-dynamics compensation, then replays it and renders the result as a GIF. The interception was tuned by hand (trial and error, mainly the look-ahead time for each fruit); no model is trained.

## Directory layout

```
3d-fruit-ninja-simulation/
├── 3Dfruitninjasimulation.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── mujoco_menagerie/
    └── universal_robots_ur10e/
```

## Installation

```bash
git clone https://github.com/nehaghosh-research/3d-fruit-ninja-simulation.git
cd 3d-fruit-ninja-simulation
python -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install jupyterlab         # to open and run the notebook
```

## Robot model

`mujoco_menagerie/` contains only the UR10e model, trimmed from `mujoco_menagerie.zip`, so there is nothing else to download after cloning. The model comes from the [Google DeepMind MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) and is released under BSD-3-Clause (Copyright 2018 ROS Industrial Consortium); see [its license](mujoco_menagerie/universal_robots_ur10e/LICENSE).

The notebook loads the meshes from `mujoco_menagerie/universal_robots_ur10e/assets/`, a path relative to the folder it runs in.

## Running the notebook

Start Jupyter from the repository root and open the notebook:

```bash
jupyter lab 3Dfruitninjasimulation.ipynb
```

Run the cells from top to bottom, with these points in mind:

- **Skip the `!unzip` and `!pip install` cells.** The assets are already extracted and the dependencies are installed above.
- **Windows and macOS: skip the `MUJOCO_GL = 'egl'` cell.** EGL is Linux only, and MuJoCo rejects the value on other systems. On a headless Linux machine or Google Colab, run it.

The run writes `robot_free_fall.xml` (the generated scene) and `robot_dynamics_simulation.gif` (the recording).

## Results

From the outputs saved in the notebook (15 s of simulated time, MuJoCo 3.4.0):

| Fruit | Look-ahead time | Hit at |
|------:|----------------:|-------:|
| 0 | 0.10 s | 1.0 s |
| 1 | 0.10 s | 3.6 s |
| 2 | 0.10 s | 6.2 s |
| 3 | 0.25 s | 8.7 s |
| 4 | 0.05 s | 11.6 s |
| 5 | 0.01 s | 13.5 s |

- **6 of 6 launched fruit hit, final score 60** (10 points per fruit).
- A hit means the end effector came within 0.15 m of the fruit's center.
- The last fruit also needed a stronger damped Jacobian correction and velocity matching to be reached.
- Spawn positions and velocities are deterministic. The tuning is specific to this throw sequence.
