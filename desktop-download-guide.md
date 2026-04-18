# デスクトップ版 Claude ダウンロードガイド

このガイドでは、デスクトップ版 Claude のダウンロードとインストール方法を説明します。

## 対応プラットフォーム

- macOS (Intel / Apple Silicon)
- Windows (x64 / ARM64)
- Linux (CLI 版のみ対応)

## 必要なもの

- Claude Pro / Max / Team のいずれかのサブスクリプション、または API クレジット付きの Claude Console アカウント
- インターネット接続（初回ログイン時）

## ダウンロードリンク（公式）

### macOS
- [Claude Desktop for macOS (Universal DMG)](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect)

### Windows
- [Claude Desktop for Windows (x64)](https://claude.ai/api/desktop/win32/x64/setup/latest/redirect)
- [Claude Desktop for Windows (ARM64)](https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect)

## インストール手順

### macOS
1. 上記の DMG ファイルをダウンロードします。
2. ダウンロードした `.dmg` ファイルを開きます。
3. `Claude` アイコンを `Applications` フォルダにドラッグします。
4. `Applications` フォルダから Claude を起動します。
5. 初回起動時に Claude アカウントでサインインします。

### Windows
1. 上記のインストーラをダウンロードします（x64 または ARM64）。
2. ダウンロードした `.exe` ファイルを実行します。
3. インストーラの指示に従ってセットアップを完了します。
4. スタートメニューから Claude を起動します。
5. 初回起動時に Claude アカウントでサインインします。

## Claude Code を使う

デスクトップ版アプリには Claude Code（コーディングアシスタント）が統合されています。

1. Claude Desktop を起動します。
2. サイドバーの **Code** タブを開きます。
3. 作業するプロジェクトフォルダを選択します。

## Claude Code CLI（ターミナル版）

ターミナルから利用したい場合は、以下の方法でインストールできます。

### macOS / Linux
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows (PowerShell)
```powershell
irm https://claude.ai/install.ps1 | iex
```

### Homebrew (macOS)
```bash
brew install --cask claude-code
```

### WinGet (Windows)
```powershell
winget install Anthropic.ClaudeCode
```

インストール後、ターミナルで `claude` コマンドを実行してサインインします。

## 各バージョンの比較

| 機能 | Web (claude.ai) | デスクトップアプリ | Claude Code CLI | VS Code 拡張 |
|------|-----------------|-------------------|-----------------|--------------|
| ファイル編集 | 制限あり | 可能 | 可能 | 可能 |
| コマンド実行 | 不可 | 可能 | 可能 | 可能 |
| エージェント機能 | 不可 | 可能 | 可能 | 可能 |

## 参考リンク

- [Claude Code 公式ドキュメント](https://code.claude.com/docs/en/overview.md)
- [クイックスタートガイド](https://code.claude.com/docs/en/quickstart.md)
- [Web 版 Claude Code](https://claude.ai/code)
