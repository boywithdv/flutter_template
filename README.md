# Flutter Template

Flutterアプリケーション開発のためのテンプレートプロジェクトです。Melosを使用したモノレポ構造で、効率的な開発環境を提供します。

## 📋 プロジェクト概要

このプロジェクトは以下の特徴を持っています：

- **Melosモノレポ**: 複数のパッケージを効率的に管理
- **Flutter 3.50.4 / Dart 3.14**: FVM（`.fvmrc`）でバージョンを固定
- **マルチプラットフォーム**: iOS、Android、Web、Desktop対応
- **開発環境**: VS Code設定付き
- **Riverpodアーキテクチャ**: Clean Architecture + Riverpodによる状態管理

## 🏗️ アーキテクチャ

このテンプレートは、PlantUMLシーケンス図に基づいたRiverpodアーキテクチャを採用しています：

### 3層アーキテクチャ

- **Presentation層**: UIとユーザーインタラクション
- **Domain層**: ビジネスロジックとエンティティ
- **Infrastructure層**: 外部データソースとの通信

### Riverpodパターン

- **Query/Subscription**: `ref.watch`によるデータ取得・購読
- **Refresh**: `ref.refresh`によるデータの再取得
- **Mutation**: `ref.read`によるデータの変更

詳細については、[ARCHITECTURE.md](./ARCHITECTURE.md)を参照してください。

## 🚀 新しいプロジェクトを作成

このテンプレートから新しいプロジェクトを作成する方法については、[TEMPLATE_USAGE.md](./doc/TEMPLATE_USAGE.md)を参照してください。

### クイックスタート

```bash
# 自動スクリプトを使用（推奨）
./scripts/create_project.sh my_awesome_app

# 作成されたプロジェクトに移動
cd my_awesome_app
code .
```

## 🏗️ プロジェクト構造

```sh
flutter_template/
├── .vscode/                 # VS Code設定
├── packages/
│   └── flutter_app/        # メインFlutterアプリケーション
│       ├── lib/
│       ├── android/
│       ├── ios/
│       ├── web/
│       ├── linux/
│       ├── macos/
│       ├── windows/
│       └── pubspec.yaml
├── .fvmrc                  # Flutterのバージョン指定
├── pubspec.yaml            # ルートpubspec（workspace・Melos設定）
└── README.md
```

## 🚀 セットアップ

### 前提条件

- [FVM](https://fvm.app/)
- Flutter SDK 3.50.4（Dart 3.14.4）
- Melos 8.11.1以上
- Androidビルド: JDK 17以上
- iOSビルド: Xcode（iOS 15.0以上が対象）

### インストール手順

1. **リポジトリをクローン**

   ```bash
   git clone <repository-url>
   cd flutter_template
   ```

2. **Flutter SDKをインストール**

   ```bash
   fvm install   # .fvmrc のバージョンを取得
   fvm use
   ```

   以降の `flutter` / `dart` コマンドは、FVMのSDKにPATHを通すか `fvm flutter` / `fvm dart` に読み替えて実行してください。

3. **Melosをインストール**

   ```bash
   dart pub global activate melos
   ```

4. **依存関係をインストール**

   ```bash
   melos bootstrap
   ```

## 📦 主要パッケージ

| パッケージ | バージョン | 用途 |
|---|---|---|
| material_ui | ^1.14.0 | Material Designウィジェット |
| flutter_riverpod / riverpod_annotation | ^3.5.0 / ^4.0.8 | 状態管理 |
| riverpod_generator | ^4.0.10 | Riverpodのコード生成 |
| auto_route / auto_route_generator | ^11.2.0 / ^10.7.0 | ルーティング |
| shared_preferences | ^2.5.6 | ローカル保存 |
| build_runner | ^2.16.2+1 | コード生成の実行 |
| melos | ^8.11.1 | モノレポ管理 |

- Flutter 3.47以降 `package:flutter/material.dart` は非推奨です。`package:material_ui/material_ui.dart` を使ってください。
- `build_runner` 2.17系は `build` 5系が必要ですが、`auto_route_generator` と `index_generator` が未対応のため2.16系を使っています。

## 🎯 アプリケーションの実行

### VS Codeから実行

1. VS Codeでプロジェクトを開く
2. `F5`キーを押すか、デバッグパネル（Ctrl+Shift+D）を開く
3. ドロップダウンメニューから **"flutter_template_app"** を選択
4. 緑の再生ボタンをクリック

### ターミナルから実行

```bash
# アプリディレクトリに移動
cd packages/flutter_app

# アプリを実行
flutter run
```

### 特定のプラットフォームで実行

```bash
# iOSシミュレーター
flutter run -d ios

# Androidエミュレーター
flutter run -d android

# Webブラウザ
flutter run -d chrome

# macOS
flutter run -d macos

# Linux
flutter run -d linux

# Windows
flutter run -d windows
```

## 🧪 テストの実行

```bash
# 全パッケージのテストを実行
melos test

# 特定のパッケージのテストを実行
cd packages/flutter_app
flutter test
```

## 📱 アプリケーションのビルド

### リリースビルド

```bash
cd packages/flutter_app

# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS
flutter build ios --release

# Web
flutter build web --release

# macOS
flutter build macos --release

# Linux
flutter build linux --release

# Windows
flutter build windows --release
```

## 🛠️ 開発ツール

### Melosコマンド

```bash
# 全パッケージの依存関係を更新
melos clean
melos bootstrap

# 全パッケージでコマンドを実行
melos exec -- "flutter pub get"
melos exec -- "flutter analyze"
melos exec -- "flutter test"
 
# バレルファイル（domain.dart など）を生成
melos index
```

### コード生成

```bash
# Riverpod / AutoRoute のコードを生成
melos gen

# 変更を監視して自動生成
melos gen:watch
```

### コード分析

```bash
# 全パッケージでコード分析を実行
melos exec -- "flutter analyze"
```

## 📦 パッケージ管理

このプロジェクトはMelosを使用してモノレポを管理しています：

- **pubspec.yaml**: ルート依存関係・workspace・Melos設定（`melos:` セクション）
- **packages/flutter_app/pubspec.yaml**: アプリ依存関係

新しいパッケージを追加する場合は、`packages/`ディレクトリ内に作成し、ルート`pubspec.yaml`の`workspace:`に追加してください。

## 🔧 設定ファイル

### VS Code設定 (.vscode/launch.json)

- **flutter_template**: ルートディレクトリから起動
- **flutter_template_app**: `packages/flutter_app`ディレクトリから起動

### 分析設定 (analysis_options.yaml)

Flutter Lintsを使用したコード品質チェックが有効になっています。

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🤝 コントリビューション

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add some amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

## 📞 サポート

問題や質問がある場合は、GitHubのIssuesページでお知らせください。

---

**Happy Fluttering! 🚀**
