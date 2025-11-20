# Quick Start

## Installation

### Install from NuGet

```powershell
dotnet add package NurbsSharp
```

Or add a package reference to your project file.

## Basic Usage

Here's a basic example of creating and evaluating a NURBS surface.

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;
using System;

// 1. Set parameters
int degreeU = 3;
int degreeV = 3;

// Define knot vectors (Clamped Uniform)
var knotsU = new double[] { 0, 0, 0, 0, 1, 1, 1, 1 };
var knotsV = new double[] { 0, 0, 0, 0, 1, 1, 1, 1 };
var kvU = new KnotVector(knotsU);
var kvV = new KnotVector(knotsV);

// 2. Create control points (4x4 grid)
ControlPoint[][] controlPoints = new ControlPoint[4][];
for (int i = 0; i < 4; i++)
{
    controlPoints[i] = new ControlPoint[4];
    for (int j = 0; j < 4; j++)
    {
        // Create a planar grid and vary height with Z coordinate
        controlPoints[i][j] = new ControlPoint(i, j, Math.Sin(i) * Math.Cos(j));
    }
}

// 3. Create the surface
var surface = new NurbsSurface(degreeU, degreeV, kvU, kvV, controlPoints);

// 4. Evaluate (get coordinates at u=0.5, v=0.5)
var point = surface.GetPos(0.5, 0.5);
Console.WriteLine($"Evaluated Point: {point}");
```