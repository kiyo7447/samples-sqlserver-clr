# SQL Server SQL CLR のサンプル

SQL Serverの関数とトリガーをC#で実装する、SQL CLRのサンプルです。

## 構成

`SQL_CLR/` の主なファイルは次のとおりです。

- `SqlFunctionTest.cs`: 2つの整数を足すユーザー定義関数
- `SqlTriggerTest.cs`: `Table1` の更新時に動くトリガー
- `Table1.sql`、`Table1History.sql`: テーブル定義

## 開き方

`SQLServer.sln` を、SQL Server Data Toolsを入れたVisual Studioで開きます。
