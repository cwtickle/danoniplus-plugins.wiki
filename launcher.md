# _launcher

> 種別: 基盤, js / 作者: [@kwbredda3](https://github.com/kwbredda3) / [ソースコード](https://github.com/cwtickle/danoniplus-plugins/tree/main/_launcher)

## 概要 / Overview

カスタムJSの設定とボタンを、1 つの画面にまとめる基盤です。対応したカスタムJSは、設定を「宣言」（データ）として書いておくだけで、遊ぶ人がランチャーの画面から設定を変えられます。

- ランチャーも、通常のカスタムJSです。ブラウザの拡張機能が無くても動作します。
- 対応したカスタムJSは、ランチャーが無いページでも、今までどおり動きます。
- 本体のファイルと変数は書き換えません。

## 対応バージョン / Supported Versions

v27.8.1 以降

動作を確かめた本体: v27.8.1・v38.2.2・v39.8.23・v50.5.4・v53.0.0

## 導入方法 / Installation

### 作品に入れる

このリポジトリの `_launcher/js/` にある `danoni_launcher.js` を作品の js のフォルダに置き、`customjs` に足します。
どの順に並べてもかまいません。ランチャーが後から読み込まれても、先に登録されたカスタムJSを拾います。

```
|customjs=danoni_launcher.js,danoni_xxx.js|
```

画面の右上（既定の位置）に丸いボタンが出て、押すとランチャーの画面が開きます。
ランチャーの画面には、対応したカスタムJSが 1 本 1 行で並びます。行を押して広げると、そのカスタムJSの設定が出ます。

対応したカスタムJSが 1 本も無いページでは、丸いボタンは出ません（ランチャー自身は数えません。`quiet` のものだけのときも出ません）。

### カスタムJSを対応させる（カスタムJSの作者向け）

カスタムJSは、設定の画面を自分では作らず、どんな設定やボタンを持っているかを「宣言」として書きます。
既存のカスタムJSなら、全体を `(() => { … })();` で包み、冒頭に宣言と二重読み込みの確かめを、最後に登録を足します。設定の値は、使うたびに `def.values` から読むようにします。

```js
(() => {
    // 1. 宣言
    const def = {
        id: `bg-tint`,                                   // このリポジトリでのフォルダ名と同じ
        name: { ja: `背景に色をのせる`, en: `Background tint` },
        version: `0.2.0`,
        settings: [
            { key: `enabled`, type: `toggle`, label: { ja: `使う`, en: `Enable` }, default: false },
            { key: `color`, type: `color`, label: { ja: `色`, en: `Color` }, default: `#286eff` },
            { key: `amount`, type: `number`, label: { ja: `濃さ`, en: `Strength` },
              min: 5, max: 60, step: 5, default: 25, unit: `%` },
        ],
        values: { enabled: false, color: `#286eff`, amount: 25 },   // ランチャーが無ければ、このまま
        onChange: () => apply(),                                    // 値が変わったら呼ばれる
    };

    // 2. 二重読み込みの確かめ（2 回目は何もしない）
    const list = (window.g_danoniPlugins ??= []);
    if (list.some(p => p.id === def.id)) return;

    // 3. ここから先は、ふつうのカスタムJS。設定は def.values から読む
    const apply = () => { /* def.values.enabled・color・amount を使う */ };
    apply();

    // 4. 登録
    list.push(def);
})();
```

例にある `bg-tint`（背景に色をのせる）と、下記の「作品の作者が値を決める・固定する」にある `judgdist` は、説明のための例で、このリポジトリには入っていません。

#### 宣言の項目

| 項目 | 必須 | 中身 |
|---|---|---|
| `id` | ○ | 英数字と `. _ -` で 40 文字まで。このリポジトリに入れるカスタムJSは、そのフォルダ名と同じにします。入れていないものは、ほかと重ならない名前にします |
| `name` |  | 表示名。文字列か `{ ja, en }` |
| `version` |  | 版を表す文字列 |
| `description` |  | 1 行の説明。文字列か `{ ja, en }` |
| `settings` |  | 設定の並び。型は下の表のとおりです |
| `actions` |  | ボタンの並び。下の「ボタン（actions）」のとおりです |
| `values` |  | いまの値 `{ key: 値 }`。ランチャーが無いときは、この値のまま使われます。初めは、各設定の `default` と同じ値を書いておきます。ランチャーがあると、「設定項目」の「値の決まり方」の順で決めた値に書き換わります（`values` のオブジェクトはそのままで、中の値だけが変わります） |
| `onChange` |  | 値が変わったときに、設定ごとに呼ばれます。引数は `(key, value, values)`。遊ぶ人が変えたときのほか、登録の直後に、ランチャーが保存した値や作品の指定を当てはめて `values` が変わったときにも呼ばれます |
| `affectsPlay` |  | `true` なら、判定や操作に関わるという印を一覧に出します（自己申告） |
| `unsupported` |  | 使えないときの理由。入れると、一覧に薄く表示し、設定は出しません。本体が古い、必要なファイルを読み込めなかった、などのときに使います。登録したあとで入れても、消してもかまいません |
| `quiet` |  | `true` なら、登録されているのが `quiet` のものだけのページでは、ランチャーの丸いボタンを出しません。`quiet` でないものが 1 本でもあれば丸いボタンを出し、一覧には `quiet` のものも並びます。拡張機能などが、作品を選ばずにどのページにも入れるカスタムJS向けです |

#### 設定の型（4 つ）

| `type` | 中身 | 値を選ぶ部品 | ほかの項目 |
|---|---|---|---|
| `toggle` | オン／オフ | 設定の行そのものがスイッチ | `default` |
| `select` | 決まった選択肢 | 並んだボタンから選ぶ | `options`・`default` |
| `number` | 決まった範囲の数 | −・＋のボタン、つまみ、数字の欄 | `min`・`max`・`step`・`default`・`unit` |
| `color` | 色コード `#rrggbb` | 色の見本、コードの欄、色を選ぶ部品、すぐ選べる色の候補 | `default`・`presets`・`alpha` |

- どの型も、`key` と `label` を書きます。`key` は、英字で始まり、英数字と `_` だけでできた名前です。`note` で 1 行の補足を足せます。
- `select` の `options` は、値の並びか、`{ value, label }` の並びです。
- `color` の `presets` は、すぐ選べる色の候補の並びです。省くと、既定の 12 色が出ます。
- `color` に `alpha: true` を付けると、値は `#rrggbbaa` になり、不透明度のつまみが出ます。
- **設定の出し分け:** 設定に `when: { key: 'mode', is: 'color' }` と書くと、同じカスタムJSの設定 `mode` が `'color'` のときだけ、その設定の行を出します。`is` には値の並びも書けます。隠れている間も、値は消えずに効いたままです。
- `enabled` という名前の `toggle` は、そのカスタムJS全体のスイッチです。畳んだままの行で押せます。オフの間は、ほかの設定の行とボタン（actions）を出しません。

#### ボタン（actions）

```js
actions: [{
    key: `graph`,
    label: { ja: `グラフを開く／閉じる`, en: `Open / close the graph` },
    screens: [`result`],
    run: () => toggle(),
}],
```

- `screens` には、ボタンを出す本体の画面を、`g_currentPage` の値で書きます。省くと、ランチャーが出る画面ならどこでも出ます。
- その画面で使えるボタンは、ランチャーの画面の一覧で、畳んだままの行の下に出ます。広げなくても押せます。
- 押すと、ランチャーの画面を閉じてから `run()` を呼びます。
- 本体の画面に自分でボタンを足す代わりに、ここへ置けます。両方に置いてもかまいません。

## 設定項目 / Configuration

### ランチャー自身の設定

ランチャーの画面の一覧の、いちばん下にある「ランチャー」の行で変えます。

| 設定 | 選べる値 | 既定 |
|---|---|---|
| ボタンの位置 | 左上・右上・左下・右下 | 右上 |
| 画面の色 | ダーク・ライト・端末に合わせる | ダーク |

### 値の決まり方

ランチャーがあるとき、1 つの設定の値は、次の順に見ていき、最初に当てはまったものを使います。

1. 作品の作者が固定した設定なら、その値
2. 遊ぶ人が変えて保存した値
3. 作品の作者が決めた値（固定していないもの）
4. カスタムJSの `default`

- 保存するのは、遊ぶ人が変えた値だけです。保存先は、そのサイトの localStorage の `danoni-plugins` です。
- 各カスタムJSの行を広げた所の下に「既定に戻す」が出ます（保存した値があるときだけ）。押すと、そのカスタムJSの保存した値が消え、3・4 の値に戻ります。
- 保存した値が宣言に合わないときは、その値を捨てて、3・4 の値を使います。ただし、数が範囲の外にあるだけのときは、捨てずに範囲の端の値にします。

### 作品の作者が値を決める・固定する

カスタムJSより先に読まれる場所（作品ページの `<script>` か `danoni_setting.js`）に書きます。
キーはカスタムJSの `id`、`values` の中は各設定の `key` です。どちらも、各カスタムJSの js の冒頭にある宣言で確かめられます。

```js
window.g_danoniPluginPreset = {
    'bg-tint': { values: { enabled: true, color: '#28c878', amount: 20 }, lock: ['color'] },   // 色だけ固定
    'judgdist': { values: { button: false }, lock: true },                                      // 全部固定
};
```

- `values` に、決めたい設定の値を書きます。
- `lock` は、固定する設定の `key` の並びか、全部を固定する `true` です。`values` に書いていない設定を固定したときは、カスタムJSの `default` で固定します。
- 固定した設定には、ランチャーの画面で「作品の指定」の印が付き、遊ぶ人は変えられなくなります。
- ランチャー自身の設定も、`'launcher': { values: { corner: 'bl' } }` のように決められます（`corner` はボタンの位置、`theme` は画面の色）。
- この指定を読むのはランチャーです。ランチャーが無いページでは効きません。

## 注意点 / Notes

- 読み込み中とプレイ中は、丸いボタンもランチャーの画面も消えます。本体のボタンと重なるときは、ランチャーが自動で丸いボタンを縦にずらします。
- ランチャーの画面が開いている間は、キー入力を本体のショートカットに渡しません。Esc で閉じます。
- 本体から読むのは `#canvas-frame`・`g_currentPage`・`g_localeObj` だけです。画面は `#canvas-frame` の中に置き、中身は shadow DOM に入れています（サイトの CSS とぶつかりません）。
- 文字を自由に入力する型は、わざと入れていません。外から来た文字がそのまま画面に描かれると、表示が崩れたり、スクリプトが入り込んだりするおそれがあるためです。値は、オン／オフ・選択肢・範囲の中の数・色コードに限っています。
- 値を CSS などに入れるカスタムJSは、使う前に、自分でも値の形を確かめてください。宣言は共通の配列にあるので、ランチャー以外のスクリプトからも `values` を書き換えられます。
- ランチャーは、配列 `g_danoniPlugins` に、ほかのスクリプトから使う関数をまとめたオブジェクトを `g_danoniPlugins.launcher` として置きます（配列の要素とは別です）。
  ブラウザの拡張機能などは、`g_danoniPlugins.launcher.setStore({ read, write })` で保存先を差し替えられます（どのサイトでも同じ設定にするため）。
- ランチャー自身も、`id` が `launcher` の 1 本として配列に登録しています（基盤のフォルダ `_launcher` の先頭の `_` を除いた名前）。作品の指定で、ランチャー自身の設定も決められます。

## スクリーンショット / Screenshots

カスタムJSの一覧（畳んだ形）


<img width="900" height="502" alt="50_list_dark" src="https://github.com/user-attachments/assets/ce032185-2859-4115-8c28-ef14bbb42945" />

決まった選択肢（ライフゲージの位置）


<img width="900" height="502" alt="51_select_dark" src="https://github.com/user-attachments/assets/9454d980-3d58-4bde-aab5-b9fef8d8d6a2" />

色コード（すぐ選べる色の候補）


<img width="900" height="502" alt="52_color_dark" src="https://github.com/user-attachments/assets/c6d73641-4623-4c7b-9aab-1b002be13f97" />

決まった範囲の数（画面の色: ライト）


<img width="900" height="502" alt="53_number_light" src="https://github.com/user-attachments/assets/95e0a71e-d9fc-44c4-abd8-377af04ff151" />

## 更新履歴

- 2026-11-24: [add: ランチャー（カスタムJSの設定をまとめる基盤）](https://github.com/cwtickle/danoniplus-plugins/pull/2)
