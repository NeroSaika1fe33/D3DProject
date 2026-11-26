# D3DProject

C++ と DirectX 12 を使った、3D 描画の学習プロジェクトです。ウィンドウの作成から GPU リソースの準備、モデルの読み込み、シェーダーによる描画までを一つにつなぎ、画面に立体が表示されるまでの流れを学んでいます。

現在のサンプルでは、バイナリ形式の球体モデルを読み込み、環境光・拡散反射・鏡面反射を組み合わせて描画する構成になっています。

## 実装した内容

### DirectX 12 の描画処理

デバイス、コマンドキュー、コマンドリスト、スワップチェーンを準備し、描画命令を記録して実行します。ルートシグネチャと PSO でシェーダーや描画状態を設定し、深度バッファも使用しています。

### モデルの読み込み

`StaticMeshComponent` が `.lhsm` ファイルから頂点データとサブメッシュのインデックスを読み込み、GPU バッファを作成します。描画時には頂点バッファとインデックスバッファを設定し、サブメッシュごとに描画命令を発行します。

### シェーダーによる座標変換とライティング

C++ 側からモデル・ビュー・射影行列を定数バッファで渡し、HLSL の頂点シェーダーで座標を変換します。ピクセルシェーダーでは、法線や光の方向、視線を使って物体の色を計算しています。

## 工夫した点

描画の流れを、アプリケーションのループ、DirectX 12 の共通処理、メッシュの読み込み、シェーダーに分けています。どの段階でデータを用意し、GPU に何を渡しているかを追いやすい構成を目指しています。

また、リソースバリアで描画先の状態を切り替え、フェンスで GPU の処理完了を待っています。描画命令を発行するだけでなく、CPU と GPU の処理順序も含めて学ぶための実装です。

## 主なコード

| ファイル | 主な関数 | 内容 |
| --- | --- | --- |
| [main.cpp](main.cpp) | `WinMain()` | ウィンドウ作成、初期化、描画ループ |
| [BattleFireDirect.cpp](BattleFireDirect.cpp) | `InitD3D12()`、`InitRootSignature()`、`CreatePSO()` | DirectX 12 の描画基盤 |
| 同上 | `CreateBufferObject()`、`InitResourceBarrier()`、`WaitForCompletionOfCommandList()` | バッファ作成、リソースの状態遷移、GPU との同期 |
| [StaticMeshComponent.cpp](StaticMeshComponent.cpp) | `InitFromFile()`、`Render()` | モデル読み込みと描画 |
| [ndctriangle.hlsl](Res/Shader/ndctriangle.hlsl) | `MainVS()`、`MainPS()` | 座標変換とライティング |

## 開発環境と実行方法

Windows、C++、DirectX 12、HLSL を使用しています。プロジェクトは Visual Studio の MSVC **v143** と Windows SDK を指定しています。

1. C++ の開発環境と Windows SDK を導入します。
2. [LearnD3D12.sln](LearnD3D12.sln) を開き、構成を `Debug / x64` にしてビルドします。
3. リポジトリ直下を作業ディレクトリとして起動します。

実行時に `Res/Model/Sphere.lhsm` と `Res/Shader/ndctriangle.hlsl` を相対パスで読み込みます。実行ファイルを別の場所に移す場合も、同じ位置関係で `Res/` を配置してください。

## 今後の課題

描画基盤を理解するための小さなサンプルとして、リソースの解放やエラー処理、機能の整理を進めていきます。
