[English](README.en.md)

# 絶対に押すなボタン（DontPushTheButton）

押してはいけないボタンが1個あるだけの、ブラウザだけで動くゲームです。サーバは使いません。

**アプリはこちら: https://kurimob-cmd.github.io/DontPushTheButton/** （ソース: [index.html](index.html)）

## 遊び方

1. ボタンを押さないでください
2. 押すたびに、ボタンのセリフが変わります
3. 40回を超えるとボタンが逃げ始め、50回で「おわり」が来て、途中では偽物のボタンも混ざります
4. 最後が何回なのかは、押せば分かります。回数と称号はブラウザに保存され、閉じても続きから数えられます
5. 右上のボタンで日本語／英語を切り替えられます

## 仕組み

- 単一の `index.html` のみ。記録（回数・通算・称号・言語）は localStorage に保存
- 効果音は WebAudio で生成（音声ファイルなし）

関連アプリ: [CalcMaster](https://github.com/kurimob-cmd/CalcMaster)（計算練習） / [KanjiMaster](https://github.com/kurimob-cmd/KanjiMaster)（漢字の読み練習）
- 新しいバージョンが出たら、ページ下部に更新通知が表示されます。「更新する」を押すと最新版に切り替わります。
