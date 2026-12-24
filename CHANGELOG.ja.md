# CHANGELOG

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/ohara-lab-su/log_ctrl/blob/main/CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://github.com/ohara-lab-su/log_ctrl/blob/main/CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Flog_ctrl-181717?logo=github)](https://github.com/ohara-lab-su/log_ctrl/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/log_ctrl/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/)

## v0.0.8 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.0.7 (2026-12-22)

- Python ファイルを直接実行するときに、`python` で選ばれた Python を使う。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.6 (2026-12-22)

- パッケージの `__version__` と `version.py` の `version()` で、
  インストールした配布物の版を取得できる。版番号は pyproject.toml で管理する。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

- 既存の機器の DeviceProxy 登録から共通 Factory の型を更新できる。
  `install-pyi.py` はモジュールとしてもファイルとしても起動できる。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.0.5

- Python 3.7 以上では、インストール時に `device-proxy-factory>=0.0.1` が追加されます。
  gRPC 通信には引き続き別途 `grpc_frame` が必要です。
- ログ本体、サーバー、同期・非同期クライアントで型注釈を定義時に評価するようにしました。
  ログの読み取り方法と公開メソッドの呼び出し方は変わりません。
- 配布情報にマニュアル、リポジトリ、問題報告先へのリンクを追加しました。

## v0.0.4

日英のマニュアルと API リファレンスを GitHub Pages で言語別に公開する構成にしました。

## v0.0.2

配布名を `log-ctrl` に統一しました。Python の import 名は `log_ctrl` のままです。

## v0.0.1

PyPI 公開準備。

### 変更内容

- PyPI 公開に向けたパッケージ公開準備。
- 英語版 README (`README.en.md`) を追加。
- CHANGELOG を追加。
- 日本語版 CHANGELOG (`CHANGELOG.md`) と英語版 CHANGELOG (`CHANGELOG.en.md`) を用意。

機能面の変更はありません。

## v0.0.0

初期バージョン。

### 実装内容

- `LogCtrl` によるログディレクトリの読み取り専用参照。
- 現在ログおよびローテーション済みログの `log_name` 一覧取得。
- 指定した `log_name` のローテーション日付一覧取得。
- 現在ログおよび日付指定ログの存在確認。
- ログ末尾を取得する `tail()`。
- ログディレクトリ以下のファイルを相対パスで列挙する `raw_files()`。
- ログファイルを `bytes` で取得する `read()`。
- 相対パスを指定してファイルを `bytes` で取得する `read_raw()`。
- ログディレクトリ外へのアクセスを防止するパス検証。
- `grpc_frame` を利用した独立したログ gRPC サーバー。
- `StreamCall` を利用したログファイルのチャンク転送。
- 同期 gRPC クライアント `SyncLogGrpcClient`。
- 非同期 gRPC クライアント `AsyncLogGrpcClient`。
