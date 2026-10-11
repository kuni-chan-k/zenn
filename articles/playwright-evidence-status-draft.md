---
title: "Excel提出を自動化する前に確認したい、再試行・スキップ・証跡欠落の扱い"
emoji: "🧪"
type: "tech"
topics: ["playwright", "javascript", "test", "excel"]
published: false
---

Playwrightのテスト結果を提出用の表にまとめるとき、最終結果だけを「OK／NG」に変換すると、再試行で成功したケースや、実行されていないケースを見落とします。この記事では、報告書に載せる状態を整理する小さなJavaScriptの例を示します。

対象は、既存のWebテスト結果をExcelなどの提出形式にまとめたい担当者です。ここで扱うのは判定ルールだけです。Excelファイルの生成やPlaywrightレポーターとの接続、画像ファイルの存在確認は実装していません。

サンプル入力はすべて架空のデータです。原稿とコードの作成にはAIを使用し、Node.jsで下記9ケースの判定を確認しました。

## 判定を分ける

| 状態 | 意味 |
| --- | --- |
| PASSED | 最終試行が成功し、必要な証跡がある。過去の失敗もない。 |
| FAILED | 最終試行が失敗・タイムアウト・中断。 |
| FLAKY | 最終試行は成功したが、その前の試行が成功していない。原因の確認が必要。 |
| SKIPPED | スキップされた。成功として数えない。 |
| NOT_RUN | 結果がなく、実行を確認できない。 |
| MISSING_EVIDENCE | 最終試行は成功だが、必要な証跡がない。 |
| INVALID | 想定外のステータスが含まれる。変換設定を確認する。 |

最後の試行に証跡がない場合は、再試行で成功していても `MISSING_EVIDENCE` を優先しています。報告書では「テスト結果」と「証跡の有無」を別列にすると、情報を落とさず扱えます。

## 小さな判定サンプル

次の内容を `evidence-audit.mjs` に保存し、Node.jsで `node evidence-audit.mjs` を実行します。出力JSONの `actual` と `expected` が一致することを確認できます。

```js:evidence-audit.mjs
import assert from 'node:assert/strict';

export function classify({ planned = true, attempts = [], evidenceRequired = true } = {}) {
  if (!planned || !attempts.length) return 'NOT_RUN';
  const last = attempts.at(-1);
  const known = new Set(['passed', 'failed', 'timedOut', 'skipped', 'interrupted']);
  if (attempts.some(a => !known.has(a.status))) return 'INVALID';
  if (last.status === 'skipped') return 'SKIPPED';
  if (last.status !== 'passed') return 'FAILED';
  if (evidenceRequired && !last.evidenceAvailable) return 'MISSING_EVIDENCE';
  if (attempts.slice(0, -1).some(a => a.status !== 'passed')) return 'FLAKY';
  return 'PASSED';
}

const cases = [
  ['success', {attempts:[{status:'passed',evidenceAvailable:true}]}, 'PASSED'],
  ['failed', {attempts:[{status:'failed'}]}, 'FAILED'],
  ['retry', {attempts:[{status:'failed'},{status:'passed',evidenceAvailable:true}]}, 'FLAKY'],
  ['skipped', {attempts:[{status:'skipped'}]}, 'SKIPPED'],
  ['missing', {attempts:[{status:'passed',evidenceAvailable:false}]}, 'MISSING_EVIDENCE'],
  ['not run', {attempts:[]}, 'NOT_RUN'],
  ['unknown', {attempts:[{status:'banana'}]}, 'INVALID'],
  ['timeout', {attempts:[{status:'timedOut'}]}, 'FAILED'],
  ['retry missing evidence', {attempts:[{status:'failed'},{status:'passed'}]}, 'MISSING_EVIDENCE'],
];
for (const [name,input,expected] of cases) assert.equal(classify(input), expected, name);
console.log(JSON.stringify({verified:cases.length,cases:cases.map(([name,input,expected])=>({name,input,expected,actual:classify(input)}))},null,2));
```

## 実運用へ接続するときの注意

- テストのタイトルではなく、プロジェクト・ケースID・再試行番号で結果を対応させる。同じタイトルの別テストを混ぜない。
- `evidenceAvailable` はサンプルの入力値です。実装時は実際の画像の存在や読み取り可否を確認して算出する。
- 空の結果一覧から「すべて成功」と判断しない。予定されたケース一覧との照合が必要。
- Playwright全体の中断やテスト外のエラーは、この関数では検出しない。実行単位の状態を別途記録する。
- 期待された失敗や環境別のケースをどう報告するかは、提出先のルールと合わせる。この関数はraw statusを分類するだけです。
- このコードは証跡の改変を検出せず、真正性を保証しません。

Playwrightには標準のHTML・JSONなどのレポーターがあります。提出先がそれを受け取れるなら、Excelへの変換を追加する必要はありません。[公式レポーターの説明](https://playwright.dev/docs/test-reporters)から確認できます。

---

【教材構想への意見募集】ケースIDとの対応、Excel提出の実装例、再試行・画像欠落・CI保存をまとめた税込2,980円の実践ガイドを検討しています。まだ販売していません。業務でこの提出形式が必要か、上記の内容で導入に使えそうか、足りない点をコメントで教えてください。勤務先名・顧客名・社内データを書く必要はありません。購入の約束や個別導入の依頼は受け付けていません。
