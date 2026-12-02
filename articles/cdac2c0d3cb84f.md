---
title: "AIに『目』を与えてFlutterアプリ開発を変える"
emoji: "🖼️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics:
  - "flutter"
  - "ai"
  - "widgetpreview"
published: true
published_at: "2026-12-05 00:00"
---

Flutterのアプリ開発を変えましょう。この記事は[Flutter Advent Calendar 2026](https://qiita.com/advent-calendar/2026/flutter)の5日目の記事です。

## AI時代のフローを考える

人間にあってAIエージェントにないものはいくつかありますが、その中でも、Flutterアプリ開発において致命的なのは**目**です。このため、AIエージェントにアプリのUI差分をチェックする目を、そして人間がレビューする時に便利な画像を与えることで、開発フローを改善します。

その目と画像を作るための自作ツール、それが `shutter` です。

https://pub.dev/packages/shutter

### 3つの開発フロー

ロジックやWidgetの振る舞いはUnit TestやWidget Testで、おおよそカバーできます。対して、見た目は「見る」フローが必要です。

そこで、AI以前、AI以後、そしてこの記事で提案する `shutter` を使ったAI以後の3つのフローを並べてみます。

| | AI以前 | AI以後（`shutter` なし） | AI以後（`shutter` あり） |
| --- | --- | --- | --- |
| 実装 | 人間 | AI | AI |
| 見た目の確認 | 実装者が `flutter run` とhot reloadで、書きながら見る | 人間がビルドし、画面まで操作して見る | AIが変更前後を撮り、`diff` で確かめる |
| 振る舞いの確認 | 人間がテストを書く | AIがテストを書いて回す | AIがテストを書いて回す |
| PRの画像 | 実装者が撮って貼る | 人間が撮って貼る | AIが撮って貼る |
| 人間の手 | すべて | 見た目の確認、差し戻し、スクショ、レビュー時のビルド、コードレビュー | 画像の判断、コードレビュー、残った不安点の実機確認 |

ポイントは、どこまでをAIに実現させ、人間がどこに集中するかです。

### AIには目がない

AI以後の2列を見ると、振る舞いの確認は、`shutter` の有無にかかわらずAIに移っています。AIはテストを書き、自分で回し、結果を読めます。一方で、AIには画面を見る目がありません。`shutter` がなければ見た目の確認は人間の手に残り、構造はAI以前とほとんど変わりません。

むしろ、人間の負担は重くなっています。自分で書いていたときは、hot reloadの中で書きながら確かめられました。AIが書くと、確認はAIとの往復のたびに発生する独立した作業になり、「え〜、これで直ってるの〜？」と言いながらシミュレータを立ち上げることになります。

シミュレータを立ち上げる機能なども用意されだしたので、MCPなどでAIにシミュレータのスクリーンショットを撮らせることもできますが、これは手作業の代替です。ビルドが挟まり、目的の画面まで操作する必要があるので、AIのループに組み込むには重すぎると筆者は思います。AIの速度に対して、アプリを起動して操作する手順そのものが不向きなのでしょう。

## `shutter` でAIに目を与える

`shutter` は、FlutterのWidgetを `flutter test` の上で描画してPNGにし、変更前後を比べるCLIです。アプリを起動しないので、ビルドも画面の操作も要らず、撮影は数秒もかかりません。見た目は「アプリを動かして観察するもの」から「コマンドで得られる成果物」に変わります。使い方は紹介記事にまとめています。

https://zenn.dev/koji_1009/articles/894dee0c6ba493

`shutter` は差分をAI向けに数値で出力するので、修正前後で差がないこと(=デグレがないこと)のチェックもバッチリです。^[もしも足りないものがあれば、Issueを立ててください。] 表示用の一時データを作るのはAIがサクッとやってくれるので、AIによる開発にそのまま組み込める印象です。

`shutter` が加わると、検証は次の3層になります。

| 層 | 担当 | 確かめるもの |
| --- | --- | --- |
| `shutter` | AI | 見た目（数値と画像） |
| widget test / unit test | AI | 振る舞い |
| 実機 | 人間 | 上の層で拾えない部分 |

### golden testとの違い

見た目を検証する仕組みとしては、golden testがあります。golden testは正しい仕組みで、「テスト」として、計画どおりの品質を保証するためにあります。たとえば、テキストが複数の言語で正しく描画されることを保証する、といった用途です。そうした箇所では、基準画像を実装し、メンテナンスするコストを払う意味があります。

一方で、そのメリットとコストは、開発中に払いたいものではありません。

開発中に欲しいのは、いま変えたものがどう見えるかです。`shutter` は基準画像を持たず、同じマシンで撮った2回を比べるので、コミットする基準画像も環境差もありません。paddingを1つ変えるたびに、その場で撮って比べられれば十分で、むしろその方が有益です。

`shutter` は、golden testとは違い、**意図的に**一時的な画像撮影に特化しています。

### プロンプトもスキルも要らない

AIに `shutter` を使わせるために、専用のプロンプトもスキルも要りません。筆者が依頼に添えているのは、次の一言だけです。

> shutterを使ってください。-hで使い方を確認してください

今のAIは `shutter` を知りません。このため、何らかの方法で教える必要があります。一応Dartのガイドに従いskillを同梱してありますが、気づくとは限りません。

そこで、`shutter -h` を実行すると、AIエージェントが `shutter` の使い方を把握できるようにしています。

```console
$ shutter -h
（中略）
AI agents: run `shutter agent` first — it is the step-by-step playbook. `shutter manual` is the conceptual reference.
```

AIは `shutter agent` で手順書を読み、被写体を決め、変更前後を撮り、`diff` を読み、PRに画像を貼るところまで進めます。手順書はバイナリに同梱されていて、プレビューファイルや `shell.dart` がなければ、AIが手順書に従って用意します。Flutter 3.47以上で `flutter_test` があるプロジェクトなら、どのリポジトリでも、どのAIエージェントでも、その日から使えます。

### 変化が数値で出る

`shutter diff` は、変化があったかどうかを数値で返します。紹介記事で、`PrimaryButton` の横のpaddingを24から40に変えたときの出力です。

```console
$ shutter diff latest~1 latest
# shutter ai-report v1
# （run や画像のパスなどは省略）
summary: {changed: 3, added: 0, removed: 0, unchanged: 1}
entries:
  - id: "559f2ab0c803d820.0"
    status: changed
    name: "PrimaryButton / short"
    size: [98.69, 56]
    before_size: [66.69, 56]
    diff_ratio: 0.4337
  # 以降、changed 2件と unchanged 1件が続く（省略）
```

`status` と `size` を読めば、AIは画像を見る前に、自分で判定できます。

- 幅が66.69から98.69になった：左右で16ずつ、計32広がっているので、変化の量が意図どおり
- paddingを調整したのに `unchanged`：編集が画面に届いていない
- 触っていない画面が `changed`：意図しない影響が出ている

このツールがあることで、AIは「広範な画面に影響があるかもしれないリファクタリング」のUI差分チェックとして、`shutter` を活用することがあります。人間がチェックした方が良いことは間違いないのですが、AIに「全50画面中、48画面は `shutter` でdiffがないことをチェックしました」と整理させることができれば、人間は差分が出た2画面の確認と、念のための抜き打ちチェックだけで済ませられます。

### PRに画像を貼る

`shutter diff --composite` は、before・diff・afterを1枚にまとめた画像を書き出します。これを、gh 2.99で入った `--attach` オプションでPRに貼ります。

https://github.blog/changelog/2026-09-01-github-cli-media-in-issues-pull-requests-and-comments/

```bash
gh pr create --title "..." --body-file body.md \
  --attach '.dart_tool/shutter/diffs/<diff-id>/<id>-composite.png#ボタンの余白を変更'
```

PRを開けば、コードと一緒に変更前後の画像が並んでいる。サイコーですね。PRに貼った画像は、後から「この画面はいつ変わったっけ…」と探すときの記録にもなります。

## 人間が集中する場所

これまでは、どんなタスクでも、確認の最初の一歩が人間のビルドでした。`shutter` があると、最初の一歩はAIが撮った画像になり、人間が手を動かし頭を使う場所を選べるようになります。

### 不具合修正とデザイン調整

AIへの指示の大半は、「不具合を修正して」や「paddingを調整して」といったものです。変更が局所的なので、変更前後の画像と数値で、結果を判断できます。人間はPRを開いて画像を見て、意図どおりならコードを読み、違えばその場で差し戻します。ブランチを切り替える必要も、ビルドを待つ必要も、AIに実装させた後で「本当に直っているか」を疑いながら確認する必要もありません。

Flutterの `MultiPreview` を用意しておくと、指示しなくても複数の環境の画像が並びます。

```dart:lib/preview/environments.dart
import 'package:flutter/widget_previews.dart';
import 'package:flutter/widgets.dart';

final class ScreenPreview extends MultiPreview {
  const ScreenPreview();

  @override
  // ignore: avoid_field_initializers_in_const_classes
  final List<Preview> previews = const <Preview>[
    Preview(name: 'light', size: Size(390, 844), brightness: Brightness.light),
    Preview(name: 'dark', size: Size(390, 844), brightness: Brightness.dark),
    Preview(name: 'text x1.3', size: Size(390, 844), textScaleFactor: 1.3),
    Preview(name: 'small', size: Size(320, 568)),
  ];
}
```

画面のプレビュー関数に `@ScreenPreview()` を付ければ、ライト・ダーク・文字拡大・小さい端末の4枚で撮れます。^[ダークモードを撮るには、シェル（`lib/preview/shell.dart`）でアプリの `darkTheme` を設定しておきます。]「ダークモードで崩れていないか」を毎回指示しなくても、PRに4環境の画像が並びます。

### 自走させた新機能

AIに完全に自走させて新機能を作らせた場合、実機で確かめる範囲は小さくありません。

ただし、実機に回す前に、`shutter` の画像で「人間が手を動かす水準に達しているか」を判断できます。タップや文字入力の後の状態、ダイアログやメニュー、キーボードが出た状態、アニメーションの途中まで撮れるので、新機能でも画面の状態ごとに画像が並びます。達していなければ、ビルドせずにAIへ差し戻します。達していれば、そこで初めて、残る不安点を実機で確かめます。

## 実際のPR

`shutter` 自身の開発でも、この形でPRを作っています。どれもClaude Codeで作ったPRです。

### 不具合修正

ホストのフォントへのフォールバックを広げたPRです。

https://github.com/koji-1009/shutter/pull/37

| before（`main`） | after |
| --- | --- |
| ![タミル文字やクメール文字などが豆腐になっている](/images/cdac2c0d3cb84f/fonts_before.png =320x) | ![すべての文字が描画されている](/images/cdac2c0d3cb84f/fonts_after.png =320x) |

最後の2行、タミル文字やクメール文字などが、修正前は豆腐（□）になっていて、修正後は描画されています。「直った」ことが、コードを読む前に画像で分かります。

### デザイン調整

exampleアプリの `PrimaryButton` のpaddingを、横24・縦16から横32・縦12に変えたときの合成画像です。

https://github.com/koji-1009/shutter/pull/24

![LoginFormのbefore・diff・afterを横に並べ、上に「ボタンの余白を変更」の見出しを入れた合成画像](/images/cdac2c0d3cb84f/composite_login_form.png =640x)

![PrimaryButtonのbefore・diff・afterを縦に並べた合成画像](/images/cdac2c0d3cb84f/composite_button.png =200x)

横幅いっぱいに引き伸ばされた `LoginForm` のボタンは低くなっただけで、単体の `PrimaryButton` は幅も広がっています。同じ変更が、置かれた場所によってどう出るかが、2枚で分かります。また、特定のWidgetだけを撮影することも容易です。もう、修正前後でスクロール位置を調整する必要はありません。

### 新機能

iOSとして描画する `--platform ios` を追加したPRです。

https://github.com/koji-1009/shutter/pull/39

| `--platform android`（デフォルト） | `--platform ios` |
| --- | --- |
| ![Android: 矢印の戻るボタン、左寄せのタイトル、Materialのスイッチ](/images/cdac2c0d3cb84f/platform_android.png =320x) | ![iOS: シェブロンの戻るボタン、中央寄せのタイトル、Cupertinoのスイッチ](/images/cdac2c0d3cb84f/platform_ios.png =320x) |

戻るボタン、タイトルの位置、スイッチが、iOSらしく描けているかが、画像を見ればすぐに分かります。

## おわりに

`shutter` は、AIエージェントに見た目を確かめる目を与え、人間にはレビューのための画像を渡します。始めるのに必要なのは、インストールと、AIへの一言だけです。

```bash
dart install shutter
```

紹介記事を書いた時点では、筆者も「PRに画像が付く」状態がどれほど効くのか、手応えを掴みきれていませんでした。今では、`flutter run` しないのが当たり前になっています。使ってみての感想やご要望があれば、ぜひお寄せください。

https://pub.dev/packages/shutter
