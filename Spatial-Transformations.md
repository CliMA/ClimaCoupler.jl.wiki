The coupler stores coupled fields on its user-declared grid and transforms thefields to the model-specific grids as needed.

## Supported Grid Types

## Remapping and Interpolation Methods

Remapping of fields will be done within the `couplerget` function (CHECK: no point in using a native coupler grid, right?).  E.g., in CliMA, we will need to regrid fields when component models have different:
- grids:  gnomonic vs conformal
- numerics:  FV vs CG

## Cube Generation