---
title: "Next.js + OpenNext の個人サイトを Agent Ready にした（isitagentready 86点・is-agentic 95点）"
emoji: "🤖"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["nextjs", "cloudflare", "cloudflareworkers", "seo", "ai"]
published: false
---

<!-- TODO（本人）: 書き出しの 2〜3 行。読んだきっかけと、なぜ自分のサイトでも試したか -->

unvalley さんの「[WebサイトをAgent Readyにする](https://unvalley.me/ja/blog/1793627906)」を読み、同じ構成（Next.js を OpenNext で Cloudflare Workers に載せる）の個人サイト [kuni-chan.com](https://kuni-chan.com) で同じことをやりました。

元の記事との違いは次の 3 つです。

- Markdown の出し分けを、Next.js の rewrites ではなく自前の `worker.ts`（OpenNext の Worker を包むエントリ）で行った
- robots.txt の Content-Signal を、`robots.ts` では出せないのでルートハンドラーに移した
- ついでに同じサブドメインで出している兄弟サイトも測ったら、**SPA の fallback で存在しない URL に 200 を返していた**ものが見つかった

## 結果

| | isitagentready.com（Content Site） | is-agentic.com |
| :-- | :-- | :-- |
| 改修後の kuni-chan.com | **86点**（Level 5: Agent-Native） | **95点**（Strong technical baseline） |
| 参考: 手を入れていない兄弟サイト | 43点（Level 1） | 未計測 |

改修前の kuni-chan.com は測り忘れました。isitagentready の Content Site の 7 項目で見ると、改修前は robots.txt・sitemap・AI ボット向けのルールだけが通っていて、兄弟サイトと同じ 43 点の状態でした（Link ヘッダー・Markdown・Content-Signal がなかったことは curl で確かめています）。

isitagentready の残り 1 項目は DNS-AID で、元の記事と同じく個人サイトでは見送りました。

## 1. Markdown の出し分けを worker.ts で行う

OpenNext では、`wrangler.jsonc` の `main` に自前の `worker.ts` を置き、その中から `.open-next/worker.js` を呼べます。kuni-chan.com では、もともと workers.dev からのリダイレクトと OG 画像の応答の整形をここで行っていたので、出し分けもここに足しました。

流れは次のとおりです。

1. `Accept` に `text/markdown` があり、その q 値が `text/html` 以上なら Markdown を返す
2. Markdown 版は、ビルド時に静的生成するルートハンドラー（`app/md/[...path]/route.ts`）に置き、Worker の中で内部的に取りに行く。URL は元のまま
3. HTML・Markdown どちらの応答にも `Vary: Accept` を足す
4. HTML には `Link` ヘッダーで Markdown 版・sitemap・llms.txt の場所を示す
5. 存在しないページを Markdown で頼まれたら、404 のまま Markdown を返す

q 値を見ているのは、`text/html, text/markdown;q=0.5` のように「HTML のほうがいい」と言っているクライアントに Markdown を返さないためです。

```ts:worker.ts（抜粋）
// Accept の中の media type の q 値(書かれていなければ 0)
function acceptQuality(accept: string, type: string): number {
  let best = 0;
  for (const part of accept.split(",")) {
    const [media, ...params] = part.split(";").map((s) => s.trim().toLowerCase());
    if (media !== type) continue;
    const q = params.find((p) => p.startsWith("q="));
    best = Math.max(best, q ? Number(q.slice(2)) || 0 : 1);
  }
  return best;
}

function wantsMarkdown(request: Request): boolean {
  if (request.method !== "GET" && request.method !== "HEAD") return false;
  const accept = request.headers.get("Accept");
  if (!accept) return false;
  const md = acceptQuality(accept, "text/markdown");
  return md > 0 && md >= acceptQuality(accept, "text/html");
}
```

### Vary は応答の最後の段で付ける

元の記事にあるとおり、OpenNext のキャッシュ処理を通ると Next 側で付けた `Vary` が上書きされます。Worker で応答を受け取ったあとに、既存の値（RSC 用の `rsc, next-router-state-tree, ...`）を残したまま `Accept` を足しています。

```ts:worker.ts（抜粋）
function addVaryAccept(headers: Headers): void {
  const vary = headers.get("Vary");
  const values = vary ? vary.split(",").map((v) => v.trim().toLowerCase()) : [];
  if (values.includes("accept") || values.includes("*")) return;
  headers.set("Vary", vary ? `${vary}, Accept` : "Accept");
}
```

なお、OpenNext を使わない別の Next.js 16.4 のサイト（`next start` で確認）では、ページを描く段階で Next が `Vary` を書き直すため、proxy（旧 middleware）や `next.config` の `headers()` で付けても消えました。そちらは HTML を `no-store` にしているので実害はありませんが、Next の外側（Worker やエッジ）で付けられない構成では、HTML 側の `Vary: Accept` は付かないものと思っておいたほうがよさそうです。

### Markdown 版の中身

記事は元が Markdown なので、そのまま使えます。llms-full.txt を作る処理がすでにあったので、それを関数に分けて再利用しました。トップ・記事一覧・ツールのページは、その説明を Markdown で組み立てています。

プロフィールとプライバシーポリシーは JSX で書いていて、変換の仕組みを入れるほどではなかったので、Markdown 版を手で書き写しました。本文を変えたら両方直す、という約束をコメントと CLAUDE.md に書いています。

<!-- TODO（本人）: 手で書き写す判断について、ひとこと（妥協か、割り切りか） -->

### 確かめ方

```bash
# Markdown が返る
curl -s -H 'Accept: text/markdown' https://kuni-chan.com/ | head
# HTML 側の Vary と Link
curl -sI https://kuni-chan.com/ | grep -i -E '^(vary|link)'
# 存在しないページは 404 のまま Markdown
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' -H 'Accept: text/markdown' https://kuni-chan.com/nope
```

## 2. Content-Signal は robots.ts では出せない

Next の `app/robots.ts`（`MetadataRoute.Robots`）は、`Content-Signal` のような独自の行を出せません。`app/robots.txt/route.ts` のルートハンドラーに移し、`force-static` で書き出すようにしました。

注意点は、**Content-Signal をすべてのグループに書く**ことです。名指しされたボット（`User-Agent: Googlebot` など）は自分のグループだけを読み、`User-Agent: *` のグループは読みません。kuni-chan.com は AI 検索のボットを名指しで許可し、学習用のボットを名指しで拒否しているので、`*` にだけ書くと名指しのボットには届きません。

```ts:app/robots.txt/route.ts（抜粋）
const CONTENT_SIGNAL = 'search=yes, ai-input=yes, ai-train=no'

// クローラーは自分に合うグループだけを読む(名指しされたボットは * のグループを読まない)ので、
// Content-Signal はすべてのグループに書く
function group(rule: Rule): string {
  return [
    ...rule.userAgent.map((ua) => `User-Agent: ${ua}`),
    `Content-Signal: ${CONTENT_SIGNAL}`,
    ...(rule.allow ?? []).map((p) => `Allow: ${p}`),
    ...(rule.disallow ?? []).map((p) => `Disallow: ${p}`),
  ].join('\n')
}
```

元の記事では Cloudflare の Bot Preference Sync で自動的に入っていましたが、kuni-chan.com は robots.txt を Next で生成しているので、自分で書く形にしました。

## 3. SPA の fallback で、存在しない URL に 200 を返していた

kuni-chan.com のサブドメインで出している無料ツールも、ついでに curl で確かめました。すると、Vite の SPA で作った 2 つのサイトが、存在しない URL にも **200 で index.html を返していました**。

```bash
$ curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://uetara.kuni-chan.com/llms.txt
200 text/html
```

llms.txt を置いていないのに「ある」ように見え、中身は HTML です。片方は robots.txt と sitemap.xml も同じ状態でした。エージェントやクローラーから見ると、どの URL も成功しているように見えます。

原因は配信の設定です。

- Cloudflare Workers の静的アセット配信: `wrangler.jsonc` の `assets.not_found_handling` が `"single-page-application"`
- Cloudflare Pages: ルートに `404.html` がないと SPA とみなし、ない URL に index.html を 200 で返す

どちらのサイトも、クライアント側のルーティングで使うパスは数個しかありませんでした。なので SPA の fallback をやめ、404 ページを用意しました。

```jsonc:wrangler.jsonc
"assets": {
  "directory": "./dist",
  // ない URL には dist/404.html（ビルド時に作る）を 404 のステータスで返す
  "not_found_handling": "404-page"
},
```

Pages のほうは `public/404.html` を置くだけで、ない URL に 404 が返るようになります。

同じ漏れが新しいサービスで出ないように、サービスを立ち上げるときの点検（Claude Code のスキル）に「ランダムな URL で 404 が返るか」「robots.txt・sitemap.xml・llms.txt が HTML で返っていないか」を足しました。

<!-- TODO（本人）: スコアを上げる作業より、こちらの不具合のほうが実害があった、という所感があれば -->

## 4. isitagentready は API でも測れる

isitagentready.com はブラウザから使うものですが、画面の裏で `POST /api/scan` を呼んでいます。画面の「Content Site」は、次の 7 項目だけを有効にしたものです。

```bash
curl -s -X POST https://isitagentready.com/api/scan \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://kuni-chan.com","enabledChecks":["robotsTxt","sitemap","linkHeaders","dnsAid","markdownNegotiation","robotsTxtAiRules","contentSignals"]}'
```

`enabledChecks` を付けないと、MCP Server Card や決済まわりも含めた全項目で判定されます。その場合、kuni-chan.com は Level 3 になります。

is-agentic.com は、トップ画面でスキャンした結果を `GET /api/v1/report?url=...` で読めます（API からスキャンを始めることはできません）。

## 5. is-agentic.com で残っている項目

95 点の内訳は、必須（80 点満点）が 75.6 点、推奨（20 点満点）が 16.7 点、ボーナスが 2.8 点でした。残っているのは次の 3 つです。

- **JS なしで読める本文（部分点）**: トップの見出しが H1 から H3 に飛んでいる
- **エージェント向けの「いつ使うか」（未対応）**: llms.txt に、どんなときにこのサイトを参照すべきかの節がない
- **信頼のためのページ（部分点）**: Privacy はあるが、About と Contact が見つからない（プロフィールは `/profile`、問い合わせはトップの一節にある）

<!-- TODO（本人）: 残りに手を付けるか、見送るか -->

## まとめ

- OpenNext なら、自前の `worker.ts` が Accept の出し分け・Vary・Link を足すのにちょうどいい場所だった
- Content-Signal は robots.ts では出せないので、ルートハンドラーにして全グループに書く
- スコアとは別に、SPA の fallback で全 URL が 200 になっていないかは一度確かめておく価値がある

<!-- TODO（本人）: 締めのひとこと -->
