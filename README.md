# Free-Energy Analysis of Water Uptake in Polymers for Amorphous Solid Dispersions

![GROMACS](https://img.shields.io/badge/GROMACS-2021.2-1f3d7a)
![ERmod](https://img.shields.io/badge/ERmod-1.0.4-2b6cb0)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-3a7d44)

Input files for the MD and ERmod calculations in the work titled above.

## Layout

```
common/
├── MD/              mdp files (equi1–6, prod) and itp of water
└── ER/              ERmod parameter files
<polymer>/           PVP, PVPVA, HPMC, HPMCAS, EUD-E
├── MD/              itp of the polymer
│   ├── solution/    top, and initial and equilibrated gro of run01–30
│   └── reference/   top, and initial and equilibrated gro of run01–03
└── ER/              MolPrm1, MDinfo
    └── es_lj/       MolPrm1 for ES and LJ of each atomic group
```

## ERmod input files

| Calculation | `parameters_er` | `SltInfo` | `MolPrm1` | `MDinfo` |
|---|---|---|---|---|
| Δμ (solution) | `common/ER/parameters_er_soln` | `common/ER/solution/` | `<polymer>/ER/` | `<polymer>/ER/solution/` |
| Δμ (reference) | `common/ER/parameters_er_refs` | `common/ER/reference/` | `<polymer>/ER/` | `<polymer>/ER/reference/` |
| ES (LJ) of polymer | `common/ER/es_lj_polymer/parameters_er_soln` | `common/ER/es_lj_polymer/ES/` (`LJ/`) | `<polymer>/ER/` | `<polymer>/ER/solution/` |
| ES (LJ) of atomic group | `common/ER/es_lj_atomic_group/parameters_er_soln` | `common/ER/solution/` | `<polymer>/ER/es_lj/<group>/ES/` (`LJ/`) | `<polymer>/ER/solution/` |
