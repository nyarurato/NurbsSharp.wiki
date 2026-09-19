```
BenchmarkDotNet v0.15.6, Windows 11 (10.0.26100.7171/24H2/2024Update/HudsonValley)
AMD Ryzen 5 9600X 3.90GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 9.0.307
  [Host]     : .NET 8.0.22 (8.0.22, 8.0.2225.52707), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.22 (8.0.22, 8.0.2225.52707), X64 RyuJIT x86-64-v4
```

## 0.5.0
| Method                         | Mean              | Error             | StdDev            | Gen0      | Gen1    | Allocated  |
|------------------------------- |------------------:|------------------:|------------------:|----------:|--------:|-----------:|
| BasisFunction_Run              |          28.70 ns |          0.238 ns |          0.211 ns |         - |       - |          - |
| Curve_Evaluate_p2              |          24.17 ns |          0.173 ns |          0.162 ns |         - |       - |          - |
| Curve_Evaluate_p3              |          28.84 ns |          0.153 ns |          0.143 ns |         - |       - |          - |
| Curve_Evaluate_p4              |          41.07 ns |          0.233 ns |          0.218 ns |         - |       - |          - |
| Surface_Evaluate_p2            |          84.01 ns |          0.872 ns |          0.816 ns |         - |       - |          - |
| Surface_Evaluate_p3            |         159.70 ns |          0.842 ns |          0.788 ns |         - |       - |          - |
| Surface_Evaluate_p4            |         291.38 ns |          1.556 ns |          1.456 ns |         - |       - |          - |
| Curve_GetTangent_p3            |         688.00 ns |          2.038 ns |          1.907 ns |         - |       - |          - |
| InterpolationCurve_p3          |       3,918.53 ns |         15.385 ns |         14.391 ns |    0.4349 |       - |     7296 B |
| InterpolationSurf_p3           |      25,815.04 ns |        163.415 ns |        144.863 ns |    6.5002 |  0.2747 |   108976 B |
| CurveCurveIntersection         |     287,902.70 ns |      1,020.322 ns |        904.489 ns |   25.3906 |       - |   426712 B |
| CurveSurfaceIntersection       |   3,890,813.98 ns |     10,267.574 ns |      9,604.295 ns |  167.9688 | 11.7188 |  2843964 B |
| CurveTessellate_p3_50          |       1,808.89 ns |          3.446 ns |          2.878 ns |    0.1869 |       - |     3128 B |
| SurfaceTessellate_p3_50x50     |     431,444.63 ns |      1,551.126 ns |      1,450.924 ns |    6.8359 |  1.4648 |   117832 B |
| SurfacePlaneFastIntersection   |     416,640.52 ns |      1,318.868 ns |      1,169.142 ns |   13.6719 |  0.9766 |   234008 B |
| SurfacePlaneRobustIntersection |   1,177,429.90 ns |      6,904.706 ns |      5,765.742 ns |   23.4375 |  7.8125 |   400088 B |
| SurfaceSurfaceIntersection     | 555,334,733.33 ns | 11,019,467.159 ns | 18,411,055.618 ns | 1000.0000 |       - | 17886696 B |


## 0.4.0

| Method                         | Mean                | Error             | StdDev            | Gen0         | Gen1      | Gen2      | Allocated     |
|------------------------------- |--------------------:|------------------:|------------------:|-------------:|----------:|----------:|--------------:|
| BasisFunction_Run              |            28.77 ns |          0.158 ns |          0.148 ns |            - |         - |         - |             - |
| Curve_Evaluate_p2              |            58.65 ns |          0.634 ns |          0.562 ns |       0.0564 |         - |         - |         944 B |
| Curve_Evaluate_p3              |            69.23 ns |          0.923 ns |          0.863 ns |       0.0736 |    0.0001 |         - |        1232 B |
| Curve_Evaluate_p4              |            85.56 ns |          0.930 ns |          0.870 ns |       0.0947 |    0.0002 |         - |        1584 B |
| Surface_Evaluate_p2            |           325.90 ns |          3.512 ns |          3.285 ns |       0.3047 |    0.0005 |         - |        5104 B |
| Surface_Evaluate_p3            |           395.02 ns |          3.611 ns |          3.378 ns |       0.3262 |         - |         - |        5456 B |
| Surface_Evaluate_p4            |           493.24 ns |          5.449 ns |          5.097 ns |       0.3471 |         - |         - |        5808 B |
| Curve_GetTangent_p3            |           693.02 ns |          4.976 ns |          4.654 ns |            - |         - |         - |             - |
| InterpolationCurve_p3          |         3,936.39 ns |         24.127 ns |         22.569 ns |       0.4349 |         - |         - |        7296 B |
| InterpolationSurf_p3           |        30,200.01 ns |        320.420 ns |        299.721 ns |      10.6812 |    0.2747 |         - |      178688 B |
| CurveCurveIntersection         |       364,763.06 ns |      3,136.696 ns |      2,934.067 ns |     146.4844 |    1.4648 |         - |     2458280 B |
| CurveSurfaceIntersection       |     6,388,955.69 ns |     25,050.255 ns |     22,206.398 ns |    8859.3750 |  250.0000 |   15.6250 |   145684875 B |
| CurveTessellate_p3_50          |         3,891.87 ns |         46.132 ns |         43.152 ns |       3.8681 |    0.0305 |         - |       64728 B |
| SurfaceTessellate_p3_50x50     |     1,038,833.01 ns |     14,877.036 ns |     13,188.105 ns |     822.2656 |  273.4375 |         - |    13757832 B |
| SurfacePlaneFastIntersection   |       737,887.04 ns |     10,101.369 ns |      9,448.827 ns |     550.7813 |    5.8594 |         - |     9225432 B |
| SurfacePlaneRobustIntersection |     1,677,891.72 ns |     18,401.859 ns |     17,213.110 ns |     632.8125 |   19.5313 |         - |    10612872 B |
| SurfaceSurfaceIntersection     | 1,325,949,100.00 ns | 25,997,357.745 ns | 34,705,728.810 ns | 2090000.0000 | 7000.0000 | 1000.0000 | 34181673928 B |



## 0.3.0
| Method                         | Mean                | Error             | StdDev            | Gen0         | Gen1       | Gen2      | Allocated     |
|------------------------------- |--------------------:|------------------:|------------------:|-------------:|-----------:|----------:|--------------:|
| BasisFunction_Run              |            33.94 ns |          0.618 ns |          0.516 ns |            - |          - |         - |             - |
| Curve_Evaluate_p2              |            60.56 ns |          0.725 ns |          0.605 ns |       0.0564 |          - |         - |         944 B |
| Curve_Evaluate_p3              |            71.28 ns |          0.801 ns |          0.710 ns |       0.0736 |     0.0001 |         - |        1232 B |
| Curve_Evaluate_p4              |            87.85 ns |          1.074 ns |          0.952 ns |       0.0947 |     0.0002 |         - |        1584 B |
| Surface_Evaluate_p2            |           338.21 ns |          3.582 ns |          3.175 ns |       0.3047 |     0.0005 |         - |        5104 B |
| Surface_Evaluate_p3            |           426.07 ns |          3.995 ns |          3.541 ns |       0.3262 |          - |         - |        5456 B |
| Surface_Evaluate_p4            |           516.36 ns |          7.246 ns |          6.778 ns |       0.3471 |          - |         - |        5808 B |
| Curve_GetTangent_p3            |           758.41 ns |          2.421 ns |          2.146 ns |            - |          - |         - |             - |
| InterpolationCurve_p3          |         4,019.24 ns |         22.591 ns |         18.864 ns |       0.4349 |          - |         - |        7296 B |
| InterpolationSurf_p3           |        30,936.29 ns |        611.700 ns |        654.512 ns |      10.6812 |     0.2441 |         - |      178688 B |
| CurveCurveIntersection         |       391,209.27 ns |      3,295.250 ns |      2,572.714 ns |     146.4844 |     1.4648 |         - |     2458280 B |
| CurveSurfaceIntersection       |   163,893,370.00 ns |  1,460,652.306 ns |  1,366,295.074 ns |   60500.0000 |   250.0000 |         - |  1014374264 B |
| CurveSurfaceIntersectionBVH    |     6,846,849.37 ns |    136,507.217 ns |    284,941.416 ns |    8500.0000 |   234.3750 |   15.6250 |   139760697 B |
| CurveTessellate_p3_50          |         4,084.06 ns |         43.239 ns |         40.446 ns |       3.8681 |     0.0305 |         - |       64728 B |
| SurfaceTessellate_p3_50x50     |     1,122,169.37 ns |     12,761.843 ns |     11,937.436 ns |     822.2656 |   273.4375 |         - |    13757760 B |
| SurfacePlaneFastIntersection   |       752,987.67 ns |      5,708.487 ns |      5,339.723 ns |     550.7813 |     5.8594 |         - |     9225432 B |
| SurfacePlaneRobustIntersection |     1,734,097.12 ns |      8,197.025 ns |      7,667.502 ns |     630.8594 |    29.2969 |         - |    10568232 B |
| SurfaceSurfaceIntersection     | 2,784,928,426.67 ns | 20,685,975.134 ns | 19,349,673.983 ns | 1440000.0000 | 17000.0000 | 2000.0000 | 24102913136 B |


## 0.2.0
| Method                       | Mean              | Error            | StdDev           | Gen0       | Gen1     | Allocated    |
|----------------------------- |------------------:|-----------------:|-----------------:|-----------:|---------:|-------------:|
| BasisFunction_Run            |          34.05 ns |         0.556 ns |         0.520 ns |          - |        - |            - |
| Curve_Evaluate_p2            |          60.88 ns |         0.747 ns |         0.662 ns |     0.0564 |        - |        944 B |
| Curve_Evaluate_p3            |          70.25 ns |         0.534 ns |         0.473 ns |     0.0736 |   0.0001 |       1232 B |
| Curve_Evaluate_p4            |          86.28 ns |         0.653 ns |         0.611 ns |     0.0947 |   0.0002 |       1584 B |
| Surface_Evaluate_p2          |         338.28 ns |         4.726 ns |         4.421 ns |     0.3047 |   0.0005 |       5104 B |
| Surface_Evaluate_p3          |         411.44 ns |         3.968 ns |         3.711 ns |     0.3262 |        - |       5456 B |
| Surface_Evaluate_p4          |         510.59 ns |         5.937 ns |         5.553 ns |     0.3471 |        - |       5808 B |
| Curve_GetTangent_p3          |         753.00 ns |         2.888 ns |         2.560 ns |          - |        - |            - |
| InterpolationCurve_p3        |       3,963.98 ns |        22.936 ns |        21.454 ns |     0.4349 |        - |       7296 B |
| InterpolationSurf_p3         |      30,772.67 ns |       243.316 ns |       227.598 ns |    10.6812 |   0.2747 |     178688 B |
| CurveCurveIntersection       |     897,219.54 ns |     7,174.758 ns |     6,711.273 ns |   769.5313 |   1.9531 |   12882944 B |
| CurveSurfaceIntersection     | 185,029,357.78 ns | 1,757,545.519 ns | 1,644,009.170 ns | 60333.3333 | 333.3333 | 1014374264 B |
| CurveTessellate_p3_50        |       4,815.65 ns |       218.016 ns |       635.962 ns |     3.8681 |   0.0305 |      64728 B |
| SurfaceTessellate_p3_50x50   |   1,056,343.42 ns |     8,434.802 ns |     7,477.232 ns |   822.2656 | 273.4375 |   13757760 B |

## 0.1.1
| Method                    | Mean         | Error      | StdDev     | Gen0    | Gen1   | Allocated |
|-------------------------- |-------------:|-----------:|-----------:|--------:|-------:|----------:|
| BasisFunction_Run         |     33.08 ns |   0.678 ns |   0.808 ns |       - |      - |         - |
| Curve_Evaluate_p2         |     59.43 ns |   0.644 ns |   0.602 ns |  0.0564 |      - |     944 B |
| Curve_Evaluate_p3         |     69.22 ns |   0.435 ns |   0.406 ns |  0.0736 | 0.0001 |    1232 B |
| Curve_Evaluate_p4         |     84.39 ns |   0.831 ns |   0.777 ns |  0.0947 | 0.0002 |    1584 B |
| Surface_Evaluate_p2       |    327.55 ns |   4.286 ns |   4.009 ns |  0.3047 | 0.0005 |    5104 B |
| Surface_Evaluate_p3       |    397.02 ns |   5.203 ns |   4.867 ns |  0.3262 |      - |    5456 B |
| Surface_Evaluate_p4       |    504.54 ns |   6.136 ns |   5.740 ns |  0.3471 |      - |    5808 B |
| InterpolationCurve_p3_Run |  3,971.35 ns |  55.287 ns |  51.716 ns |  0.4272 |      - |    7240 B |
| InterpolationSurf_p3_Run  | 30,488.22 ns | 249.868 ns | 233.727 ns | 10.6506 | 0.2747 |  178632 B |



## 0.1.0
| Method                    | Mean         | Error      | StdDev     | Gen0   | Gen1   | Allocated |
|-------------------------- |-------------:|-----------:|-----------:|-------:|-------:|----------:|
| BasisFunction_Run         |     33.90 ns |   0.639 ns |   0.598 ns |      - |      - |         - |
| Curve_Evaluate_p2         |    171.06 ns |   2.578 ns |   2.412 ns | 0.1185 | 0.0002 |    1984 B |
| Curve_Evaluate_p3         |    210.36 ns |   4.222 ns |   3.950 ns | 0.1674 | 0.0002 |    2800 B |
| Curve_Evaluate_p4         |    276.96 ns |   4.762 ns |   4.454 ns | 0.2313 | 0.0005 |    3872 B |
| Surface_Evaluate_p2       |  1,237.94 ns |  24.254 ns |  38.469 ns | 1.0548 | 0.0057 |   17664 B |
| Surface_Evaluate_p3       |  1,776.50 ns |  35.559 ns |  49.849 ns | 1.5335 | 0.0114 |   25672 B |
| Surface_Evaluate_p4       |  2,655.14 ns |  52.358 ns |  87.478 ns | 2.1706 | 0.0153 |   36320 B |
| InterpolationCurve_p3_Run |  4,121.16 ns |  75.133 ns |  70.280 ns | 0.4501 |      - |    7640 B |
| InterpolationSurf_p3_Run  | 33,914.89 ns | 668.833 ns | 656.883 ns | 9.7046 | 0.4883 |  162632 B |

* p means degree of NURBS.

---

<details>
<summary>Benchmark Code</summary>

```csharp
using BenchmarkDotNet.Attributes;
using NurbsSharp.Evaluation;
using NurbsSharp.Generation.Interpolation;
using NurbsSharp.Geometry;
using System.Collections.Generic;
using NurbsSharp.Core;
using System.Security.Cryptography;
using BenchmarkDotNet.Running;
using NurbsSharp.Intersection;
using NurbsSharp.Tesselation;
using NurbsSharp.Generation;

namespace Benchmarks
{
    [MemoryDiagnoser]
    public class CoreBenchmarks
    {
        private double[] _knots;
        private List<Vector3Double> _points;
        private Vector3Double[][] gridPoints;
        private NurbsCurve _curve_p2;
        private NurbsCurve _curve_p3;
        private NurbsCurve _curve_p4;
        private NurbsSurface _surface2x2;//degree 2x2
        private NurbsSurface _surface3x3;//degree 3x3
        private NurbsSurface _surface4x4;//degree 4x4
        private NurbsCurve _intersectCurveA;
        private NurbsCurve _intersectCurveB;
        private Plane plane;
        private NurbsSurface _cylinderSurface;//p1x2

        [GlobalSetup]
        public void Setup()
        {
            // Setup for BasisFunction
            _knots = new double[] { 0, 0, 0, 0, 0.2, 0.4, 0.6, 0.8, 1, 1, 1, 1 };

            // Setup for Interpolation
            _points = new List<Vector3Double>();
            for (int i = 0; i < 10; i++)
            {
                _points.Add(new Vector3Double(i, Math.Sin(i), 0));
            }

            // Setup for Evaluation (Pre-create a curve)
            _curve_p2 = GlobalInterpolator.InterpolateCurve(_points.ToArray(), 2);
            _curve_p3 = GlobalInterpolator.InterpolateCurve(_points.ToArray(), 3);
            _curve_p4 = GlobalInterpolator.InterpolateCurve(_points.ToArray(), 4);

            // Setup for Surface Evaluation
            gridPoints = new Vector3Double[10][];
            for (int i = 0; i < 10; i++)
            {
                gridPoints[i] = new Vector3Double[10];
                for (int j = 0; j < 10; j++)
                {
                    gridPoints[i][j] = new Vector3Double(i, j, Math.Sin(i) * Math.Cos(j));
                }
            }

            _surface2x2 = GlobalInterpolator.InterpolateSurf(gridPoints, 2, 2);
            _surface3x3 = GlobalInterpolator.InterpolateSurf(gridPoints, 3, 3);
            _surface4x4 = GlobalInterpolator.InterpolateSurf(gridPoints, 4, 4);

            // Setup for Curve-Curve Intersection
            var pointsA = new List<Vector3Double>();
            for (int i = 0; i < 10; i++)
            {
                pointsA.Add(new Vector3Double(i, Math.Sin(i), 0));
            }
            _intersectCurveA = GlobalInterpolator.InterpolateCurve(pointsA.ToArray(), 3);

            var pointsB = new List<Vector3Double>();
            for (int i = 0; i < 10; i++)
            {
                pointsB.Add(new Vector3Double(i, Math.Cos(i), 0));
            }
            _intersectCurveB = GlobalInterpolator.InterpolateCurve(pointsB.ToArray(), 3);

            plane = NurbsSharp.Core.Plane.YZ.Translate(new Vector3Double(5, 0, 0));
            _cylinderSurface = PrimitiveFactory.CreateCylinder(2, 5).First();//R=2,H=5
            _cylinderSurface.Translate(new Vector3Double(5, 5, 0));//move to (5,5,0)
        }

        [Benchmark]
        public double BasisFunction_Run()
        {
            // Evaluate a basis function at a specific parameter
            return BasicEvaluator.BSplineBasisFunction(2, 3, 0.5, _knots);
        }

        [Benchmark]
        public Vector3Double Curve_Evaluate_p2()
        {
            return _curve_p2.GetPos(0.5);
        }

        [Benchmark]
        public Vector3Double Curve_Evaluate_p3()
        {
            return _curve_p3.GetPos(0.5);
        }

        [Benchmark]
        public Vector3Double Curve_Evaluate_p4()
        {
            return _curve_p4.GetPos(0.5);
        }

        [Benchmark]
        public Vector3Double Surface_Evaluate_p2()
        {
            //degree 2 x 2
            return _surface2x2.GetPos(0.5, 0.5);
        }

        [Benchmark]
        public Vector3Double Surface_Evaluate_p3()
        {
            //degree 3 x 3 
            return _surface3x3.GetPos(0.5, 0.5);
        }

        [Benchmark]
        public Vector3Double Surface_Evaluate_p4()
        {
            //degree 4 x 4
            return _surface4x4.GetPos(0.5, 0.5);
        }

        [Benchmark]
        public NurbsCurve InterpolationCurve_p3_Run()
        {
            //degree 3, point 10
            return GlobalInterpolator.InterpolateCurve(_points.ToArray(), 3);
        }

        [Benchmark]
        public NurbsSurface InterpolationSurf_p3_Run()
        {
            //degree 3 x 3, point 10 x10
            return GlobalInterpolator.InterpolateSurf(gridPoints, 3, 3);;
        }

        [Benchmark]
        public List<CurveCurveIntersection> CurveCurveIntersection_Run()
        {
            return CurveCurveIntersector.Intersect(_intersectCurveA, _intersectCurveB);
        }

        [Benchmark]
        public List<CurveSurfaceIntersection> CurveSurfaceIntersection_Run()
        {
            return CurveSurfaceIntersector.Intersect(_curve_p3, _surface3x3);
        }

        [Benchmark]
        public Vector3Double Curve_GetTangent_p3()
        {
            return _curve_p3.GetTangent(0.5);
        }

        [Benchmark]
        public List<Vector3Double> CurveTessellate_p3_50()
        {
            return CurveTessellator.Tessellate(_curve_p3, 50);
        }

        [Benchmark]
        public Mesh SurfaceTessellate_p3_50x50()
        {
            return SurfaceTessellator.Tessellate(_surface3x3, 50, 50);
        }

        [Benchmark]
        public List<NurbsCurve> SurfacePlaneFastIntersection()
        {
            return SurfacePlaneIntersector.IntersectFast(_surface3x3, plane, 1e-6);
        }

        [Benchmark]
        public List<NurbsCurve> SurfacePlaneRobustIntersection()
        {
            return SurfacePlaneIntersector.IntersectRobust(_surface3x3, plane, 1e-6);
        }

        [Benchmark]
        public List<SurfaceSurfaceIntersection> SurfaceSurfaceIntersection()
        {
            return SurfaceSurfaceIntersector.Intersect(_cylinderSurface, _surface2x2, 1e-6);
        }
    }
}

```
</details>