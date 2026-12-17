# XamDataGrid:特定の値をもつレコードの背景色を変更する

XamDataGrid で、特定の値をもつレコードの背景色を変更するサンプルです。
`DataRecordCellArea` のスタイルに `DataTrigger` を設定し、`Id` フィールドの値が 3 のレコードの `Background` を変えています。ボタンのクリックで、このスタイルを XamDataGrid のリソースに動的に追加します。

詳しい解説は、KB 記事「[XamDataGrid:特定の値をもつレコードの背景色を変更する](https://kb.jp.infragistics.com/?p=3842)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataGrid_Record_Color/MainWindow.xaml): `DataRecordCellArea` を対象にしたスタイル `myColoredRecord` で、`Record.DataItem.Id` が 3 のときに背景色を設定しています。
- [MainWindow.xaml.cs](XamDataGrid_Record_Color/MainWindow.xaml.cs): ボタンのクリックで、`DataRecordCellArea` 用のスタイルを `xamDataGrid1.Resources` に追加しています。

## 実行方法

Visual Studio でソリューション `XamDataGrid_Record_Color.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7 で、Infragistics WPF 19.2 のアセンブリ (`InfragisticsWPF4.*`) を参照します。作成時点の版のまま保存してあるため、実行には Infragistics WPF 19.2 のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
