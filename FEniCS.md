To use Docker:
```
docker run -ti -v $(pwd):/root dolfinx/dolfinx:latest
```
To generate the C code of an .ufl file:
```
ffcx my_file.ufl
```

In this [example](https://github.com/Ziemnono/SofaSimpleForceField_FEniCS/blob/main/fenics/SaintVenantKirchhoff_Tetra.ufl), we generate the C kernel of a Saint Venant Kirchhoff material model for Lagrangian tetrahedron element of order 1. 