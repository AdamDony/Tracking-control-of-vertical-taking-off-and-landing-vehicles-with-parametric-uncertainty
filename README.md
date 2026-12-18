# Tracking control of vertical taking-off and landing vehicles with parametric uncertainty

Material for the paper:

> W. Dong, M. N.-A.-A. Dony, and M. Rafat, "Tracking control of vertical taking-off and landing vehicles with parametric uncertainty," *International Journal of Adaptive Control and Signal Processing*, vol. 34, no. 9, pp. 1294-1307, 2020. [doi:10.1002/acs.3143](https://doi.org/10.1002/acs.3143)

## Summary

The paper studies position and attitude tracking of a quadrotor whose mass and inertia are not known. The design has four steps. First, an immersion and invariance observer estimates the unknown mass. Second, a saturation controller is designed for the thrust. Third, a virtual controller is designed for the angular velocity, using a nonlinear transform of the Euler angles. Fourth, adaptive and robust controllers are designed for the torque to handle the unknown inertia. Simulations show that the controllers work.

## Files

| File | Content |
|---|---|
| `*.tex` | Text of the paper in LaTeX. |
| `*.jpg` | Figures of the paper. |

## Citation

```bibtex
@article{dong2020vtol,
  author  = {Dong, Wenjie and Dony, Md Nur-A-Adam and Rafat, Mohammad},
  title   = {Tracking Control of Vertical Taking-Off and Landing Vehicles with Parametric Uncertainty},
  journal = {International Journal of Adaptive Control and Signal Processing},
  volume  = {34},
  number  = {9},
  pages   = {1294--1307},
  year    = {2020},
  doi     = {10.1002/acs.3143}
}
```
