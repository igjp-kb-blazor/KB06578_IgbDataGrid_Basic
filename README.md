# IgbDataGrid サンプル

Ignite UI for Blazor の旧データグリッド IgbDataGrid (`DataGrid` タグ) を、Blazor WebAssembly アプリに表示する簡易なサンプルです。
プロジェクトでデータグリッドを使うための手順と、`List<SaleInfo>` をデータソースにバインドする例を示しています。
IgbDataGrid は非推奨のコントロールで、このサンプルは作成時点の版のまま保存してあります。

詳しい解説は、KB 記事「[IgbDataGrid サンプル](https://kb.jp.infragistics.com/?p=6578)」を参照してください。

## ポイント

- [wwwroot/index.html](Blazor_Grid/wwwroot/index.html): Ignite UI for Blazor のスクリプト `_content/IgniteUI.Blazor/app.bundle.js` を読み込んでいます。
- [Program.cs](Blazor_Grid/Program.cs): `AddIgniteUIBlazor(typeof(DataGridModule))` で DataGrid モジュールを登録しています。
- [Pages/Index.razor](Blazor_Grid/Pages/Index.razor): `DataGridModule.Register` を呼び出し、`DataGrid` に `SaleInfo` のリストをバインドして、各列を `NumericColumn`、`TextColumn`、`DateTimeColumn` で定義しています。

## 実行方法

Visual Studio でソリューション `Blazor_Grid.sln` を開いて実行してください。
ターゲットフレームワークは net5.0 で、NuGet パッケージ `IgniteUI.Blazor` 21.1.55 を使います。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
