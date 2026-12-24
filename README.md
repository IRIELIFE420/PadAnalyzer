# PadAnalyzer

**測定を、もっと自然に。**

Windows向けの無料ゲームパッドテスター・コントローラー測定ソフトウェアです。コントローラーの入力をPCで観測し、測定結果を確認・保存・比較できます。

## 公式サイト / Official website

- [Windows版・使い方 / Windows gamepad tester](https://irielife420.com/padanalyzer)
- [Web簡易版 / Free online gamepad tester](https://irielife420.com/padanalyzer-web) — ブラウザで入力確認。No download required; not for polling-rate or stick-curve measurements.

## ダウンロード / Download

[最新版 / Latest release](../../releases/latest)

Windows x64向けのポータブル版とインストール版を選べます。実行ファイルは未署名です。配布元と同梱のSHA-256をご確認ください。

Choose a portable ZIP or a Windows installer from the release assets. The executables are unsigned. Verify the publisher and SHA-256 before running them.

## 主な機能

- 入力モニターと入力履歴、操作チェック
- ポーリングレート測定、外周精度、更新間隔、入力分解能とステップ
- スティックカーブ、静止時の安定性、センター復帰などの測定
- ボタン・十字キー・トリガーの観測と専用測定
- Insights、左右それぞれの結果、履歴と比較
- PNG・記事用レポート・CSV・JSON・AI分析用データ
- 日本語と英語、ライトとダーク、オフラインヘルプ

## はじめ方

1. 正式リリースのWindows x64用ファイルをダウンロードします。
2. ポータブル版はすべて展開して PadAnalyzer.exe を開きます。インストール版はセットアップを実行します。
3. 入力モニターで反応を確認し、画面上部の測定を選びます。機種名の入力は任意です。

ポーリングレートはPCで観測した入力変化の頻度です。物理的な入力遅延やUSBの通信頻度は直接測定しません。フリーカーブの横軸は手動操作時間の割合であり、物理的な移動距離ではありません。

測定や履歴保存にネット接続は不要です。自動送信・アカウント登録・自動更新はありません。外部AIはユーザー自身が内容を確認して使用します。

保存先は両版とも `%LOCALAPPDATA%\PadAnalyzer` です。アンインストール時に履歴・設定を削除しない設計です。バックアップはアプリを終了して行ってください。

## English

**Simple Testing. Smart Analysis.**

PadAnalyzer is a free gamepad tester and controller input analysis tool for Windows. It brings live inputs, PC-observed polling-rate measurements, stick curves, rim and stability measurements, buttons and triggers, Insights, history, comparison and image/data exports into one offline application.

Extract the portable ZIP and run PadAnalyzer.exe, or install for the current Windows user. Start with Input monitor, then choose Polling rate or Curve test. Selecting a model is optional.

Polling rate describes changes observed by the PC. The free curve uses elapsed operation time as its horizontal axis. USB bus frequency, physical displacement and physical input latency are not directly measured. Tests, local history and built-in help do not require an account or internet connection.

Both editions use `%LOCALAPPDATA%\PadAnalyzer`. Uninstallation is designed to preserve local measurement data and preferences. Close the app before backing up or updating.

Developed by KENJIRO / IRIELIFE!-Blog.
Publisher: https://irielife420.com/

Third-party notices and model sources are included with the application.

This repository is the official distribution location; the PadAnalyzer application source is not included.
