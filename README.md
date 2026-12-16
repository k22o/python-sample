# Python Sample プロジェクト

- [概要](#概要)
- [ディレクトリ構成](#ディレクトリ構成)
- [セットアップ](#セットアップ)
- [起動方法](#起動方法)
- [テストの実行](#テストの実行)
- [備考](#備考)

## 概要

Python の最小構成を示すサンプルリポジトリです。次の要素を含みます。

- モジュール化 (src レイアウト)
- テストコード (unittest)
- uv によるパッケージ管理
- 環境変数の利用 (python-dotenv)
- 型ヒント

`samples` には、その他の Python の機能のサンプルがあります。

## ディレクトリ構成

```text
src/python_sample/   アプリケーション本体
  samples/           Python の機能のサンプル
  utils/             ユーティリティ関数
test/                テストコード
```

## セットアップ

```shell
uv sync
cp .env.example .env
```

`.env` は git 管理の対象外です。値は各自で設定してください。

## 起動方法

```shell
uv run python-sample

# サンプルの実行
uv run python -m python_sample.samples.decorator
```

<details>
  <summary>venv を使った旧手順</summary>

```shell
python3 -m venv .venv  # 作成済みなら不要
source .venv/bin/activate
pip3 install -e .
python3 -m python_sample.main
```

</details>

## テストの実行

```shell
# 全テストの実行
uv run python -m unittest discover test

# 特定のテストファイルの実行
uv run python -m unittest test.utils.test_utils

# 個別のテストクラスの実行
uv run python -m unittest test.test_calculator.TestCalculator
```

テストのディレクトリを追加するときは、`__init__.py` も置いてください。
置かないと `discover` がそのディレクトリを検出しません。

## 備考

作成時の手順は次のとおりです。

1. 公式サイトの手順で uv をインストールする。
2. 次のコマンドを実行する。

```shell
uv init
uv add python-dotenv
```

その後、手動で src レイアウトへ移行しました。
最初から src レイアウトで作る場合は `uv init --package` を使います。
