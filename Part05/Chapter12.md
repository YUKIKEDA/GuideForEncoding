# 第12章 技術標準とベストプラクティス

本章では、Web、データベース、電子メール、JSON/XML における文字コードの扱い、照合順序、セキュリティ、IANA の charset 名、ロケールとデフォルトエンコーディングを学びます。

---

## 12.1 Web（HTML/CSS/HTTP）での文字コード

### HTML での指定

HTML5 では、**UTF-8** を推奨し、`<meta charset="UTF-8">` で文書のエンコーディングを指定します。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>ページタイトル</title>
</head>
```

- **配置**：`<head>` 内の**先頭**（最初の 1024 バイト以内）に置くのが望ましい
- **BOM**：UTF-8 の BOM は付けなくてよい（仕様上も不要）

### HTTP での指定

サーバーは `Content-Type` ヘッダで charset を指定できます。

```
Content-Type: text/html; charset=UTF-8
Content-Type: application/json; charset=UTF-8
```

**優先順位**：HTTP ヘッダ > HTML の `meta charset` > 自動検出

```mermaid
flowchart TB
    A[クライアントが解釈]
    B{Content-Type に<br>charset あり?}
    C[HTTP の charset を使用]
    D{meta charset あり?}
    E[HTML の charset を使用]
    F[自動検出]
    A --> B
    B -->|あり| C
    B -->|なし| D
    D -->|あり| E
    D -->|なし| F
```

### CSS での指定

CSS ファイルの先頭で `@charset` を指定できます（省略時は親文書やリンク元に従う）。

```css
@charset "UTF-8";
```

### ベストプラクティス

- **一律 UTF-8**：HTML、CSS、JavaScript、API レスポンスは UTF-8 に統一
- **メタ情報を必ず記述**：`meta charset` と HTTP の `Content-Type` を一貫させる
- **BOM なし**：UTF-8 には BOM を付けない

---

## 12.2 データベースでの文字セット設定

### 文字セットと照合順序

多くの RDBMS では、**文字セット**（charset）と**照合順序**（collation）を指定します。

- **文字セット**：格納する文字の符号化（UTF-8、EUC-JP など）
- **照合順序**：比較・ソートのルール（大文字小文字の区別、アクセントの扱いなど）

### 主なデータベースの設定

| データベース        | 文字セット指定                 | 推奨値                                |
| ------------------- | ------------------------------ | ------------------------------------- |
| **MySQL / MariaDB** | `CHARACTER SET utf8mb4`        | `utf8mb4`（絵文字を含む完全な UTF-8） |
| **PostgreSQL**      | `ENCODING 'UTF8'`              | `UTF8`                                |
| **SQL Server**      | `COLLATE` で照合順序を指定     | `Japanese_CI_AS` 等、要件に応じて     |
| **SQLite**          | 内部的には UTF-8 または UTF-16 | 接続時に指定                          |

### MySQL の utf8 と utf8mb4

- **utf8**：最大3バイト。絵文字（4バイト）は格納できない
- **utf8mb4**：4バイトまで対応。**新規は utf8mb4 を推奨**

### 接続時とカラムの指定

クライアントとデータベース間のエンコーディングが一致していないと文字化けします。

```sql
-- MySQL の例
SET NAMES utf8mb4;

-- テーブル作成時
CREATE TABLE users (
  name VARCHAR(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci
);
```

---

## 12.3 電子メールのMIMEエンコーディング

### MIME と charset

電子メールでは **MIME**（Multipurpose Internet Mail Extensions）で、本文や添付の**Content-Type** と **charset** を指定します。

```
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: base64
```

### Content-Transfer-Encoding

メール本文が 7ビット経路を通過する場合、8ビットデータはエンコードする必要があります。

| 方式                 | 説明                                    |
| -------------------- | --------------------------------------- |
| **7bit**             | 7ビットのみ。ISO-2022-JP 等で使う       |
| **quoted-printable** | 非 ASCII を `=XX` 形式でエンコード      |
| **base64**           | バイナリ化。8ビットデータを安全に送信   |
| **8bit**             | 8ビットのまま（経路が対応している場合） |

### メールヘッダのエンコード

**Subject** や **From** などに非 ASCII を含める場合、**MIME エンコード**（B エンコード）を使います。

```
Subject: =?UTF-8?B?5pel5pys6Kqe?=
```

`=?charset?encoding?encoded-text?=` の形式です。

### ベストプラクティス

- **本文**：UTF-8 + Base64 または Quoted-Printable
- **ヘッダ**：UTF-8 で B エンコード
- **旧式システム**：ISO-2022-JP + 7bit が必要な場合もある

---

## 12.4 JSON/XMLでのUnicode

### JSON

JSON は **Unicode**（UTF-8、UTF-16、UTF-32）でエンコードすることが仕様で定められています。実務では **UTF-8** がほとんどです。

- 文字列内の非 ASCII は、**ユニコードエスケープ**（`\uXXXX`）で記述可能
- バイト列としては UTF-8 を推奨。BOM は付けない

```json
{"name": "日本語", "emoji": "\uD83D\uDE00"}
```

### XML

XML では、宣言でエンコーディングを指定します。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root>日本語</root>
```

- **encoding** が省略された場合は UTF-8 または UTF-16 と解釈される（BOM の有無で判断）
- 実務では **UTF-8** が標準的

### API での Content-Type

```
Content-Type: application/json; charset=UTF-8
Content-Type: application/xml; charset=UTF-8
```

charset は省略されることが多いですが、日本語等を含む場合は明示すると安全です。

---

## 12.5 照合順序とソート（Collation）

### 照合順序とは

**照合順序**（Collation）は、文字列の**比較**と**ソート**のルールです。同じ文字セットでも、照合順序が違えば並び順が変わります。

### 主なオプション

| オプション                   | 説明                                      |
| ---------------------------- | ----------------------------------------- |
| **CI**（Case Insensitive）   | 大文字・小文字を区別しない                |
| **CS**（Case Sensitive）     | 大文字・小文字を区別する                  |
| **AI**（Accent Insensitive） | アクセントを区別しない                    |
| **AS**（Accent Sensitive）   | アクセントを区別する                      |
| **Unicode**                  | Unicode の照合アルゴリズム（UCA）に基づく |

### 日本語での注意点

- **ひらがなとカタカナ**：同じ音で並べるか、別扱いにするか
- **濁点・半濁点**：清音と濁音の並び順
- **漢字**：読み順、部首順、コードポイント順など

データベースやアプリケーションで、**どの照合順序を使うか**を要件に応じて決めます。

```mermaid
flowchart LR
    A[文字列 A, B]
    B[照合順序]
    C[比較結果]
    D[ソート結果]
    A --> B --> C
    B --> D
```

---

## 12.6 セキュリティ上の注意（overlong UTF-8、正規化による脆弱性等）

### Overlong UTF-8

**Overlong encoding** とは、本来より長いバイト列で同じコードポイントを表現することです。UTF-8 では、例えば `0x2F`（`/`）を `0xC0 0xAF` のように不正にエンコードできる可能性があり、過去にはパス区切り等のチェックをバイパスする脆弱性に利用されたことがあります。

**対策**：UTF-8 のデコーダは**最短形式のみ**を受理し、冗長表現を拒否する実装にする。

### 正規化による脆弱性

**Unicode 正規化**の違いを利用した攻撃があります。例えば、`U+0061`（a）と `U+0430`（キリル文字の а）は見た目が似ており、**同形異義文字**（homograph）としてフィッシング等に悪用されることがあります。

**対策**：
- ドメイン名や ID では、許可する文字を**制限**する
- **Punycode** 等で国際化ドメインを検証する
- 正規化をした上で比較し、許可リストと照合する

### その他の注意

| 脅威                   | 対策                                               |
| ---------------------- | -------------------------------------------------- |
| 文字列長の解釈違い     | バイト数と文字数を区別し、制限を明確にする         |
| マルチバイトの途中切り | 境界を考慮して切り出し、不正なバイト列を生成しない |
| 入力検証               | 想定する文字セット・スクリプトに制限する           |

---

## 12.7 IANA Charset名の表記ゆれ

### IANA と Charset Registry

**IANA**（Internet Assigned Numbers Authority）は、**Character Sets** の登録リストを維持しています。同じ符号化方式でも、複数の名前が登録されていたり、大文字小文字の違いがあったりします。

### 主な表記ゆれ

| 正規名（例）  | 別名・表記ゆれ                       |
| ------------- | ------------------------------------ |
| `UTF-8`       | `utf-8`、`utf8`、`unicode-1-1-utf-8` |
| `Shift_JIS`   | `csShiftJIS`、`shift-jis`、`x-sjis`  |
| `Windows-31J` | `cp932`、`csWindows31J`              |
| `EUC-JP`      | `csEUCPkdFmtJapanese`、`euc_jp`      |

### 実務での推奨

- **正規名**を優先する（`UTF-8`、`Shift_JIS`、`Windows-31J` 等）
- ライブラリや API が受け付ける名前を確認し、環境ごとの互換性をテストする
- HTML の `charset` や HTTP の `Content-Type` では、**小文字の `utf-8`** が広く使われる

```mermaid
flowchart LR
    A[IANA Registry]
    B[UTF-8]
    C[utf-8]
    D[utf8]
    A --> B
    B -.-> C
    B -.-> D
```

---

## 12.8 ロケールとデフォルトエンコーディング

### ロケールとは

**ロケール**（Locale）は、言語、地域、文字コードなどの**地域設定**をまとめたものです。環境変数で指定され、多くのプログラムがこれに従ってデフォルトのエンコーディングなどを決めます。

### 主な環境変数

| 変数       | 説明                               |
| ---------- | ---------------------------------- |
| `LANG`     | デフォルトのロケール               |
| `LC_ALL`   | 全カテゴリを上書き                 |
| `LC_CTYPE` | 文字分類（エンコーディングに影響） |

例：
- `LANG=ja_JP.UTF-8`：日本語、UTF-8
- `LANG=en_US.UTF-8`：英語（米国）、UTF-8

### デフォルトエンコーディングへの影響

| 環境        | デフォルトエンコーディング                                    |
| ----------- | ------------------------------------------------------------- |
| **Linux**   | `LANG` の `.UTF-8` 等から決定                                 |
| **macOS**   | 通常 UTF-8                                                    |
| **Windows** | システムロケール（CP932 等）またはコードページ                |
| **Python**  | プラットフォームのロケール（`locale.getpreferredencoding()`） |

### 推奨

- **明示指定を優先**：ファイルや通信では、なるべくエンコーディングを明示する
- **環境変数の設定**：`LANG=ja_JP.UTF-8` などで UTF-8 を指定する
- **CI/CD・コンテナ**：`LANG=C.UTF-8` や `LC_ALL=C.UTF-8` で挙動を固定することがある

---

## 本章のまとめ

- **Web**：HTML、HTTP、CSS で UTF-8 と charset を明示。BOM は付けない
- **データベース**：utf8mb4（MySQL）や UTF8（PostgreSQL）を推奨。照合順序を要件に合わせて設定
- **メール**：UTF-8 + Base64/QP。ヘッダは MIME エンコード
- **JSON/XML**：UTF-8 が標準。BOM は付けない
- **照合順序**：ソート・比較のルール。CI/CS、Unicode などを用途に応じて選択
- **セキュリティ**：overlong UTF-8、同形異義文字、入力検証に注意
- **IANA charset**：表記ゆれがある。正規名を優先しつつ互換性を確認
- **ロケール**：デフォルトエンコーディングに影響。明示指定を基本とする

→ 次章では、**漢字と日本語の特殊事情**（機種依存文字、異体字、外字など）を学びます。
