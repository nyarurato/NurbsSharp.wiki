# サンプル

## Sample 0: 基本的な曲線の作成

制御点とノットベクトルを手動で定義してNURBS曲線を作成する最も基本的な例です。

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;

// 次数
int degree = 2;

// ノットベクトル (Clamped)
// ノットの数 = 制御点の数 + 次数 + 1
double[] knots = new double[] { 0, 0, 0, 0.5, 1, 1, 1 };
KnotVector knotVector = new KnotVector(knots, degree);

// 制御点
ControlPoint[] controlPoints = new ControlPoint[]
{
    new ControlPoint(0, 0, 0),
    new ControlPoint(5, 10, 0),
    new ControlPoint(10, 0, 0),
    new ControlPoint(15, -10, 0),
};

// 曲線の生成
var nurbsCurve = new NurbsCurve(degree, knotVector, controlPoints);

// 評価
var pt = nurbsCurve.GetPos(0.25);
Console.WriteLine($"Point at u=0.25: {pt}");
```

## Sample 0.5: 基本的なサーフェスの作成

制御点のグリッドとU/V方向のノットベクトルを定義してNURBS曲面を作成します。

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;

int degreeU = 1;
int degreeV = 1;

// 2x2 の制御点グリッド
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

// ノットベクトルの生成ヘルパーを使用
KnotVector knotU = KnotVector.GetClampedKnot(degreeU, controlPoints.Length);
KnotVector knotV = KnotVector.GetClampedKnot(degreeV, controlPoints[0].Length);

// サーフェスの生成
var nurbsSurface = new NurbsSurface(degreeU, degreeV, knotU, knotV, controlPoints);
```

## Sample 1: 点列からの曲線補間 (Global Curve Interpolation)

与えられた点列を通る曲線を自動生成します。

```csharp
using NurbsSharp.Core;
using NurbsSharp.Generation.Interpolation;

// 通過させたい点列
var points = new Vector3Double[]
{
    new Vector3Double(0, 0, 0),
    new Vector3Double(1, 2, 0),
    new Vector3Double(2, 3, 0),
    new Vector3Double(3, 2, 0),
    new Vector3Double(4, 0, 0)
};
int degree = 3;

// 補間を実行
// InterpolateCurve は点列を通るような制御点とノットベクトルを計算して曲線を返します
var curve = GlobalInterpolator.InterpolateCurve(points, degree);
```

## Sample 2: 点群グリッドからの曲面補間 (Global Surface Interpolation)

格子状の点群を通る曲面を自動生成します。

```csharp
using NurbsSharp.Core;
using NurbsSharp.Generation.Interpolation;

// 5x5 の点群データを生成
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

// 補間を実行
var surface = GlobalInterpolator.InterpolateSurf(points, degreeU, degreeV);
```

## Sample 3: テッセレーションとエクスポート

NURBSサーフェスをメッシュに変換し、STLファイルとして保存します。

```csharp
using NurbsSharp.Tesselation;
using NurbsSharp.IO;
using System.IO;

// surface は作成済みの NurbsSurface とします
int divideN = 20; // 分割数

// メッシュ化
var mesh = SurfaceTessellator.Tessellate(surface, divideN, divideN);

// STLファイルへ出力
using (var fs = new FileStream("output.stl", FileMode.Create, FileAccess.Write))
{
    await STLExporter.ExportAsync(mesh, fs);
}
```
