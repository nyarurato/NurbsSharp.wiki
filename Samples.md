# Samples

## Sample 0: Basic Curve Creation

The most basic example of creating a NURBS curve by manually defining control points and a knot vector.

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;

// Degree
int degree = 2;

// Knot vector (Clamped)
// Number of knots = number of control points + degree + 1
double[] knots = new double[] { 0, 0, 0, 0.5, 1, 1, 1 };
KnotVector knotVector = new KnotVector(knots, degree);

// Control points
ControlPoint[] controlPoints = new ControlPoint[]
{
    new ControlPoint(0, 0, 0),
    new ControlPoint(5, 10, 0),
    new ControlPoint(10, 0, 0),
    new ControlPoint(15, -10, 0),
};

// Create the curve
var nurbsCurve = new NurbsCurve(degree, knotVector, controlPoints);

// Evaluate
var pt = nurbsCurve.GetPos(0.25);
Console.WriteLine($"Point at u=0.25: {pt}");
```

## Sample 0.5: Basic Surface Creation

Create a NURBS surface by defining a grid of control points and U/V direction knot vectors.

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;

int degreeU = 1;
int degreeV = 1;

// 2x2 control point grid
ControlPoint[][] controlPoints = new ControlPoint[][]
{
    new ControlPoint[]
    {
        new ControlPoint(0,0,0),
        new ControlPoint(10,0,5),
    },
    new ControlPoint[]
    {
        new ControlPoint(0,10,0),
        new ControlPoint(10,10,5),
    }
};

// Use knot vector generation helper
KnotVector knotU = KnotVector.GetClampedKnot(degreeU, controlPoints.Length);
KnotVector knotV = KnotVector.GetClampedKnot(degreeV, controlPoints[0].Length);

// Create the surface
var nurbsSurface = new NurbsSurface(degreeU, degreeV, knotU, knotV, controlPoints);
```

## Sample 1: Curve Interpolation from Point Sequence (Global Curve Interpolation)

Automatically generate a curve that passes through a given sequence of points.

```csharp
using NurbsSharp.Core;
using NurbsSharp.Generation.Interpolation;

// Point sequence to pass through
var points = new Vector3Double[]
{
    new Vector3Double(0, 0, 0),
    new Vector3Double(1, 2, 0),
    new Vector3Double(2, 3, 0),
    new Vector3Double(3, 2, 0),
    new Vector3Double(4, 0, 0)
};
int degree = 3;

// Execute interpolation
// InterpolateCurve calculates control points and knot vector to pass through the points and returns the curve
var curve = GlobalInterpolator.InterpolateCurve(points, degree);
```

## Sample 2: Surface Interpolation from Point Grid (Global Surface Interpolation)

Automatically generate a surface that passes through a grid of points.

```csharp
using NurbsSharp.Core;
using NurbsSharp.Generation.Interpolation;

// Generate 5x5 point cloud data
var points = new Vector3Double[5][];
for (int i = 0; i < 5; i++)
{
    points[i] = new Vector3Double[5];
    for (int j = 0; j < 5; j++)
    {
        double x = i;
        double y = j;
        double z = Math.Sin(x * 0.5) * Math.Cos(y * 0.5);
        points[i][j] = new Vector3Double(x, y, z);
    }
}

int degreeU = 3;
int degreeV = 3;

// Execute interpolation
var surface = GlobalInterpolator.InterpolateSurf(points, degreeU, degreeV);
```

## Sample 3: Tessellation and Export

Convert a NURBS surface to a mesh and save it as an STL file.

```csharp
using NurbsSharp.Tesselation;
using NurbsSharp.IO;
using System.IO;

// Assume surface is a pre-created NurbsSurface
int divideN = 20; // Division count

// Tessellate to mesh
var mesh = SurfaceTessellator.Tessellate(surface, divideN, divideN);

// Export to STL file
using (var fs = new FileStream("output.stl", FileMode.Create, FileAccess.Write))
{
    await STLExporter.ExportAsync(mesh, fs);
}
```
