# evar0801

専門学校（Tech.C.）の1年生です。友人と遊ぶゲームサーバーを、AI を動かして作り、直し、運用しています。

いちばん時間をかけているのは、Valheim の mod **[Everheim](https://github.com/evar0801/everheim)** です。3か月で C# 約16万行、非公開の元リポジトリで 677 コミットになりました（[週ごとの記録](https://github.com/evar0801/everheim/blob/main/docs/DEVLOG.md)）。
コードは AI（Claude Code）に書かせています。何を作るか、出てきた物の検査、直し方は自分が決めます。

**[ポートフォリオ](https://evar0801.github.io/)** ／ [直した不具合の例](https://github.com/evar0801/everheim/blob/main/docs/CASES.md) ／ [設計と失敗の記録](https://evar0801.github.io/notes/)

## ゲームの mod とサーバー

### [everheim](https://github.com/evar0801/everheim)

<!-- MEDIA:readme-everheim -->
[![長老が両腕を振りかぶり、地面へ叩きつける](https://raw.githubusercontent.com/evar0801/evar0801.github.io/main/img/everheim-readme.gif)](https://evar0801.github.io/#game)
<!-- /MEDIA:readme-everheim -->

<sub>体の見た目は Valheim（Iron Gate AB）のもの。Unity のエディタで描き出した画面</sub>

Unity で作られたゲーム Valheim の mod（C# ／ BepInEx）。ボスの技、魔法、ダンジョン、装備のバランスに手を入れ、友人と遊ぶ専用サーバーで動かしています。

- 地上の重さを直して 27.9fps → 97.0fps、別の回は 25.7fps → 84.2fps（沼の墓の地上・自分の PC の1人ホストで計測。友人の端末では未計測）
- 新しい版は署名つきでサーバーから届き、ゲームを再起動すると反映される
- [動画の18本](https://evar0801.github.io/#game)のうち17本は、動きを自分が言葉で決め、AI に Unity を操作させて組み、良し悪しを自分が判断した。自分で姿勢から作ったのはロングソードの構えの1本
- ゲームを起動しない試験で先に落とし、通し試験は最後に回す

### [respawnkeeper](https://github.com/evar0801/respawnkeeper)

ゲームサーバーが落ちたら、原因を探し、直せる物だけ直して起こし直す見張り役（PowerShell）。人が止めたサーバーは起こしません。自動の再起動は設定で入れるまで動かず、実運用で自動修復が動いた実績はまだありません。

### Minecraft の mod

- [fc8weight](https://github.com/evar0801/fc8weight) 装備の重さと筋力の mod。[設計ログ](https://github.com/evar0801/fc8weight/blob/main/docs/DESIGN_LOG.md)に、捨てた案とその理由を残しています
- [ShauraDungeonMod](https://github.com/evar0801/ShauraDungeonMod) 約12,000行のダンジョンとボスの mod。AI との会話が詰まった理由まで README に書きました

## AI エージェントの関所

### [claude-harness](https://github.com/evar0801/claude-harness)

[![tests](https://github.com/evar0801/claude-harness/actions/workflows/test.yml/badge.svg)](https://github.com/evar0801/claude-harness/actions/workflows/test.yml)

「子エージェントは合計6体まで」と書いておいたのに、Claude は30体を出して5時間の利用枠を使い切りました。
それから、決まりを文章ではなく、道具を呼ぶ瞬間に走る Python のフックに置き換えています。そのうち9本を公開しました。

| フック | 止めるもの | 差し戻した数（2026-12-17 時点） |
|---|---|---|
| `spawn_gate` | 許していない子エージェントの起動 | 127回（10月4日から） |
| `brief_gate` | 決まりを満たさない依頼文（元の発言の逐語が無い、など） | 2,893件のうち1,289件（10月15日から） |
| `completion_gate` | 理由のない途中の停止 | 3,544回のうち38回（10月25日から） |

### [brownie](https://github.com/evar0801/brownie)

席を外している間、溜めた作業を1件ずつ使い捨ての Claude Code セッションで進めます。司令塔は LLM ではなく Python です。

## セキュリティ

[MCP-IDS](https://github.com/atmatsuda/techc_hack7) は、外の文章に仕込まれた命令に AI エージェントが騙される瞬間を、通信の途中で捕まえるツールです。ハッカソンのチームで実装を受け持ち、AI を使って作りました（[コミット履歴](https://github.com/atmatsuda/techc_hack7/commits/main/)）。

## 自分について

Tech.C.（4年制）1年、スーパーホワイトハッカー専攻。SRE を目指しています。

白紙から自分でコードを書く力は、まだ弱いです。AI が書いた物について「何か・なぜ選んだか・他と比べてどうか・どこで壊れるか」に答えられるまでは、完成にしないと決めて練習しています。

指摘や提案は、各リポジトリの Issue へどうぞ。
