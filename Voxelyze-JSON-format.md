_This document describes the json format that Voxelyze natively reads and writes. The json data fully describes a voxel object to simulate, but does not contain any state information - all voxels will begin at their nominal locations. All units are SI standard._

## Minimal example

This example describes a 3-voxel cantilever beam extending from the origin in the positive x direction and being pulled downwards at its tip.

```json
{
    "voxelSize": 0.005,
    "materials": [
        {
            "youngsModulus": 1000000.0,
            "density": 1000.0,
        }
    ],
    "voxels": [ 0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0 ],
    "externals": [
        {
            "fixed": [true,true,true,true,true,true],
            "voxelIndices": [ 0 ]
        },
        {
            "force": [ 0.0, 0.0, -1.0 ],
            "voxelIndices": [ 2 ]
        }
    ]
}
```

### Explanation

```json
"voxelSize": 0.005
```
The unit size of voxels in this simulation in meters. Here we are utilizing 5mm cubic voxels

```json
"materials": []
```
The material library. Each material has an implicit index according to its order in the array, beginning with zero.

```json
{
    "youngsModulus": 1000000.0,
    "density": 1000.0,
}
```
The sole material in this example. This material has a Young’s modulus of 1 MegaPascal and a density of 1000 Kg/m3, representing a soft rubber.

```json
"voxels": [ 0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0 ]
```
The main array describing both the locations and materials for all voxels in the form of integers  x0, y0, z0, materialIndex0, x1, y1, z1, materialIndex1, x2, .... Here, a voxel at a location index of (0,0,0) uses material index 0. A second voxel is found at (1,0,0) also using material index of 0. Likewise a third at (2,0,0). The order of each quartets describing a voxel is unimportant, but an implicit 0-based index is implied to each voxel in the order they are recorded.

```json
"externals": []
```
The externals array specifies all boundary conditions such as external fixation to ground, external prescribed displacements, and external forces that may operate on voxels.

```json
{
    "fixed": [true,true,true,true,true,true],
    "voxelIndices": [ 0 ]
}
```
The voxel at location (0,0,0) (index 0 of the “voxels” array) is fixed in all 6 degrees of freedom. Degrees of freedom are ordered according to X, Y, Z translations, then X, Y, Z rotations.

```json
{
    "force": [ 0.0, 0.0, -1.0 ],
    "voxelIndices": [ 2 ]
}
```
The voxel at location (2,0,0) (index 2 of the voxels array) has a force of 1 newton applied in the negative Z (downward) direction.

## Valid tags

### Object Root:
The root object contains global parameters as well as an array of materials, an array describing voxel locations+materials. and an array of externals (boundary conditions). A voxel size and at least one material are always required.

Key | Type | Rqd? | Units | Default value | Range | Notes
--- | --- | --- | --- | --- | --- | ---
voxelSize | number | Y | meters | n/a | (0,∞) | 
materials | object[] | Y | | n/a | | At least 1 material required
voxels | integer[] | N | | n/a | |
externals | object[] | N | | n/a | | 
relativeAmbientTemperature | number | N | °C | 0 | (-∞,∞) | 0 = no thermal expansions
gravityAcceleration | number | N | m/s2 | 0 | (-∞,∞) | Negative is downwards. 1G = -9.81m/s2
floorEnabled | boolean | N | | false | | A floor present at Z=0
collisionsEnabled | boolean | N | | false | | Prevents self intersection of voxels


### Materials:
Materials may be defined either as linear (using a youngs modulus) or non-linear using a series of strain-stress data points. One or the other must be present for a valid material. For the non-linear option data points are specified in two equal-length arrays. strainData contains ascending strain values and stressData contains the corresponding stress value for each. an initial (0,0) data point is assumed and should not be included in the arrays.

Density should be specified if the dynamic simulation will be utilized. Poissons ratio should only be specified if volumetric effects are necessary - otherwise it will slow the simulation noticeably. 

Key | Type | Rqd? A | Rqd? B | Units | Default value | Range | Notes
--- | --- | --- | --- | --- | --- | --- | ---
youngsModulus | number | Y | n/a | N/m2 | n/a | (0,∞) | Used only for linear materials
epsilonFail | number | N | n/a | m/m | -1 | [εyld,∞) | failure strain - only linear materials
strainData | number[] | n/a | Y | m/m | n/a | (0,∞) | Used only for non-linear materials
stressData | number[] | n/a | Y | N/m2 | n/a | (0,∞) | Used only for non-linear materials
density | number | N | N | Kg/m3 | 1000 | (0,∞) | Required for dynamics
name | string | N | N |  | “” |  | 
red | integer | N | N |  | -1 | [0,255] | 
green | integer | N | N |  | -1 | [0,255] | 
blue | integer | N | N |  | -1 | [0,255] | 
alpha | integer | N | N |  | -1 | [0,255] | 
poissonsRatio | number | N | N |  | 0 | [0,0.5) | non-zero reduces simulation speed
CTE | number | N | N |  | 0 | (-∞,∞) | Coefficient of Thermal Expansion
staticFriction | number | N | N |  | 0 | [0,∞) | coefficient of static friction
kineticFriction | number | N | N |  | 0 | [0,∞) | coefficient of kinetic friction
internalDamping | number | N | N |  | 1 | [0,∞) | 
globalDamping | number | N | N |  | 0 | [0,∞) | viscous damping to ground
collisionDamping | number | N | N |  | 0 | [0,∞) | 
externalScaleFactor | number[3] | N | N |  | [1,1,1] | (0,∞) | 

###Externals:

An external can be applied to multiple voxels, but multiple externals should not reference the same voxel. Externals are used to apply boundary conditions to a voxel, including fixing it in place, constraining it a prescribed displacement (translation or rotation), and/or applying a force or moment.

If a particular degree of freedom is fixed, the force or moment in that dof will be ignored. Likewise if a dof is unfixed the prescribed displacement will be ignored. A mixture of fixed and forced degrees of freedom is allowed with one exception: if any angular degrees of freedom are fixed then all will be fixed to avoid potential singularities during large deformations.

Key | Type | Rqd? | Units | Default value | Range | Notes
--- | --- | --- | --- | --- | --- | ---
voxelIndices | integer[] | Y |  | n/a |  | Voxels this external applies to
fixed | boolean[6] | N |  | [f,f,f,f,f,f] |  | Translation x,y,z, rotation x,y,z
translate | number[3] | N | meters | [0,0,0] | (-∞,∞) | Only affects fixed dof’s
rotate | number[3] | N | radians | [0,0,0] | (-∞,∞) | rotation vector, only fixed dof’s
force | number[3] | N | newtons | [0,0,0] | (-∞,∞) | ignored for fixed dof’s
moment | number[3] | N | newtons | [0,0,0] | (-∞,∞) | ignored for fixed dof’s




