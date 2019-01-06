F# kit by noobtuts.com

# 始める前に

`Window/F＃Kit`を選択し、ダウンロードボタンをクリックしてダウンロードフォルダからそれをインストールするだけで不足しているかもしれないコンポーネントをダウンロードしてインストールします。

# 利用ガイド

1. Project エリアを右クリックして、`Create/F＃ Script`を選択します。
2. 開いて変更します。
3. F＃kitが再構築するのを待ちます。
4. ゲームオブジェクトを選択し、`[Add Component]/[スクリプト]`をクリックして追加します。

# 注釈
  - `Xamarin/MonoDevelop/Visual Studio`で使用する場合、 `.sln` と `.fsproj` ファイルは、プロジェクトのデフォルトの `.sln` ファイルの隣りにあります。
  - .fs files can't be dragged onto GameObjects directly. Always select
    Add Component->Scripts->Script.fs instead.
  - F# kit looks in the default install directory for Xamarin etc.
    If you installed in another location, you can either reinstall in the
    default location or modify the F# kit Scripts accordingly.
  - Do not move or rename the F#kit folder.

How F# kit works:
  - It detects .fs file changes with an Editor Extension
  - It then creates a complete Xamarin F# Library solution
  - It then builds the solution
  - Results can then be found in the F#Out folder

Future:
  - Unity talked about using Xamarin some day. Then F# kit wouldn't have to
    download it manually, which will make everything simpler.
  - Your F# scripts are only aware of UnityEngine.dll. They can't refer to other
    C# scripts and such.