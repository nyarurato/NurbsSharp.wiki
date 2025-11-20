# 使い方

NurbsSharpは機能ごとに名前空間が分かれています。ここでは主要な名前空間とクラスについて説明します。

## アーキテクチャ概要

ライブラリは主に以下のコンポーネントで構成されています。

- **Core**: 基本的なデータ型と数値計算ヘルパー
- **Geometry**: NURBS曲線・曲面などの幾何形状クラス
- **Generation**: 補間やプリミティブ生成などの生成アルゴリズム
- **Evaluation**: 形状の評価（座標計算など）を行うクラス
- **Operation**: 形状に対するトポロジー操作（分割、結合など）
- **IO**: ファイル入出力
- **Tesselation**: メッシュ化機能

## 主要な名前空間

### `NurbsSharp.Core`
基本的な数値型やヘルパーを提供します。
- `KnotVector`: ノットベクトルを管理するクラス。
- `ControlPoint`: 重み付き制御点 (x, y, z, w)。
- `Vector3Double`: 倍精度3次元ベクトル。

### `NurbsSharp.Geometry`
NURBS形状そのものを表すクラス群です。
- `NurbsCurve`: NURBS曲線。
- `NurbsSurface`: NURBS曲面。
- `Mesh`: テッセレーション結果などを格納するメッシュデータ。

### `NurbsSharp.Generation`
形状を生成するための機能を提供します。
- `PrimitiveFactory`: 円、球、箱などの基本形状を生成します。
- `GlobalInterpolator`: 点列からの曲線・曲面補間を行います。

### `NurbsSharp.Evaluation`
形状の評価を行います。通常は `NurbsCurve.GetPos` などのメソッド経由で利用されますが、高度な評価を行う場合に直接利用することもあります。
- `CurveEvaluator`: 曲線の評価。
- `SurfaceEvaluator`: 曲面の評価。

### `NurbsSharp.Operation`
形状データの編集を行います。
- `CurveKnotRefiner`: 曲線のノット挿入など。
- `SurfaceKnotRefiner`: 曲面のノット挿入など。

### `NurbsSharp.IO`
外部ファイル形式との入出力を担当します。
- `IGESExporter` / `IGESImporter`: IGES形式の入出力。
- `STLExporter`: STL形式（メッシュ）の出力。
- `OBJExporter`: OBJ形式（メッシュ）の出力。

### `NurbsSharp.Tesselation`
NURBS形状をポリゴンメッシュに変換します。
- `SurfaceTessellator`: 曲面を三角形メッシュに分割します。
