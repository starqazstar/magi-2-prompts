# MAGI-2 prompts

Community archive of long prompts for [MAGI-2](https://sand.ai/blog/magi-2/) (Sand.ai, launched 2026-11-24). One file is one clip. Copy the file and try it.

**Not an official Sand.ai repository.** The 480B weights are not in this repo. Sand.ai has said open source and a tech report will follow; no date was public when this archive was made.

[中文说明在下面。](#中文)

## What you can copy

| Path | What it is | License |
|---|---|---|
| `prompts/magi-2/*.txt` | 22 public flagship prompts, 15s–30s, verbatim | All rights reserved. Author + source URL required |
| `prompts/preview/` | 3 official preview captions from `SandAI-org/MAGI-2-preview` | Apache-2.0, 10s, ~114B, **not** the flagship |
| `catalog.json` | Index: author, post, duration, ratio, references, `seed: null` | MIT (this index only) |

Two launch films (`here`, `intro`) are listed with `prompt_path: null`. Nobody published a generation prompt for them, so this repo does not invent one.

## Seeds

`seed` is `null` on every entry. Authors did not publish a numeric sampler seed. "Seed file" here means an example prompt you can paste, not an RNG seed.

## References

Ten flagship prompts need stills or audio that are **not** in this repo (`needs_references: true`). Text alone will not lock the face, the car, or the layout. The source post has the attachments.

## Not included

- Video files. Watch the `source_url`.
- GTA / Vice City and other trademark storyboards.
- Posts that only said "prompt in the replies" when that reply text was never captured.
- Loglines that are not the generation prompt.

## Layout

```
catalog.json          index
prompts/magi-2/       480B public prompts, not relicensed
prompts/preview/      Apache-2.0 preview mirrors
LICENSE               MIT, index only
NOTICE.md             copyright and takedown
```

To ask for a file to be removed, open an issue titled `Takedown: <clip id>`.

## 中文

MAGI-2 的特点是提示词可以很长。GitHub 上原先没有一份旗舰版（480B、最长约 30 秒）的长提示词汇总，只有研究预览版 MAGI-2-preview 的 10 秒样例。这个仓库把公开帖里的全文收成可复制的种子文件。

- 官方 `@magiai_hq` 与创作者把提示词发出来，是为了让别人照着试。版权仍归原作者。这里只做署名转载，**不**把这些文字改成 MIT / Apache。
- `prompts/preview/` 才是 Apache-2.0，而且是 114B、10 秒的预览模型，不是 480B 旗舰。
- 不转存视频，只链到原帖。
- 没有人公开过随机种子数字，所以 `seed` 全部是 `null`。
- 要参考图的条目，简介里写了。图不在这个仓库里。
- 商标向的分镜（含 GTA）不收。没抓到全文的「提示词在回复里」不收。

案例站如果要接这份索引，读 `catalog.json` 即可。提示词正文不要改写。
