```
BenchmarkDotNet v0.15.6, Windows 11 (10.0.26100.7171/24H2/2024Update/HudsonValley)
AMD Ryzen 5 9600X 3.90GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 9.0.307
  [Host]     : .NET 8.0.22 (8.0.22, 8.0.2225.52707), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.22 (8.0.22, 8.0.2225.52707), X64 RyuJIT x86-64-v4
```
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


    }
}

```
</details>