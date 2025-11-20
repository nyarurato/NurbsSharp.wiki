# クイックスタート

## インストール

### NuGetからインストール

```powershell
dotnet add package NurbsSharp
```

またはプロジェクトファイルにパッケージ参照を追加してください。

## 基本的な使い方

以下は、NURBSサーフェスを作成して評価する基本的な例です。

```csharp
using NurbsSharp.Core;
using NurbsSharp.Geometry;
using System;

// 1. パラメータの設定
int degreeU = 3;
int degreeV = 3;

// ノットベクトルの定義 (Clamped Uniform)
var knotsU = new double[] { 0, 0, 0, 0, 1, 1, 1, 1 };
var knotsV = new double[] { 0, 0, 0, 0, 1, 1, 1, 1 };
var kvU = new KnotVector(knotsU);
var kvV = new KnotVector(knotsV);

// 2. コントロールポイントの作成 (4x4 グリッド)
ControlPoint[][] controlPoints = new ControlPoint[4][];
for (int i = 0; i < 4; i++)
{
    controlPoints[i] = new ControlPoint[4];
    for (int j = 0; j < 4; j++)
    {
        // 平面状のグリッドを作成し、Z座標で高さを変化させる例
        controlPoints[i][j] = new ControlPoint(i, j, Math.Sin(i) * Math.Cos(j));
    }
}

// 3. サーフェスの生成
var surface = new NurbsSurface(degreeU, degreeV, kvU, kvV, controlPoints);

// 4. 評価 (u=0.5, v=0.5 の位置の座標を取得)
var point = surface.GetPos(0.5, 0.5);
Console.WriteLine($"Evaluated Point: {point}");
```
