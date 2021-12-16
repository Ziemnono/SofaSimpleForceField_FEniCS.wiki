To use Docker:
```
docker run -ti -v $(pwd):/root dolfinx/dolfinx:latest
```
To generate the C code of an .ufl file:
```
ffcx my_file.ufl
```