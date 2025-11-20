# How to Use

NurbsSharp is organized into namespaces by functionality. This section describes the main namespaces and classes.

## Architecture Overview

The library consists primarily of the following components:

- **Core**: Basic data types and numerical computation helpers
- **Geometry**: Geometric shape classes such as NURBS curves and surfaces
- **Generation**: Generation algorithms such as interpolation and primitive creation
- **Evaluation**: Classes for evaluating shapes (coordinate computation, etc.)
- **Operation**: Topology operations on shapes (splitting, joining, etc.)
- **IO**: File input/output
- **Tesselation**: Mesh conversion functionality

## Main Namespaces

### `NurbsSharp.Core`
Provides basic numeric types and helpers.
- `KnotVector`: Class for managing knot vectors.
- `ControlPoint`: Weighted control point (x, y, z, w).
- `Vector3Double`: Double precision 3D vector.

### `NurbsSharp.Geometry`
Classes representing NURBS shapes.
- `NurbsCurve`: NURBS curve.
- `NurbsSurface`: NURBS surface.
- `Mesh`: Mesh data for storing tessellation results, etc.

### `NurbsSharp.Generation`
Provides functionality for generating shapes.
- `PrimitiveFactory`: Generates basic shapes such as circles, spheres, and boxes.
- `GlobalInterpolator`: Performs curve and surface interpolation from point sequences.

### `NurbsSharp.Evaluation`
Performs shape evaluation. Typically used through methods like `NurbsCurve.GetPos`, but can be used directly for advanced evaluations.
- `CurveEvaluator`: Curve evaluation.
- `SurfaceEvaluator`: Surface evaluation.

### `NurbsSharp.Operation`
Performs shape data editing.
- `CurveKnotRefiner`: Curve knot insertion, etc.
- `SurfaceKnotRefiner`: Surface knot insertion, etc.

### `NurbsSharp.IO`
Handles input/output with external file formats.
- `IGESExporter` / `IGESImporter`: IGES format I/O.
- `STLExporter`: STL format (mesh) output.
- `OBJExporter`: OBJ format (mesh) output.

### `NurbsSharp.Tesselation`
Converts NURBS shapes to polygon meshes.
- `SurfaceTessellator`: Divides surfaces into triangle meshes.
