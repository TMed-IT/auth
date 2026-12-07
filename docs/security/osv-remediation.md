# OSVによる依存関係の修正

自動修正または検証が完了していません。手動対応が必要なDraft PRです。

| パッケージ | 更新前 | 更新後 | 検出された脆弱性 |
| --- | --- | --- | --- |
| cross-spawn | 7.0.6 | 7.1.1 | GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f |
| glob | 14.0.2 | 14.0.6 | GHSA-c6wh-w8c3-cv3g, GHSA-qxr8-q827-836c |
| minimatch | 11.0.8 | 11.0.10 | GHSA-3924-r96c-gp9w |
| terser | 5.46.0 | 5.51.3 | GHSA-6jpm-p5cq-9q44 |
| ws | 8.21.0 | 8.23.0 | GHSA-37g9-w4hg-h9qr |
| minimatch | 11.0.3 | 手動対応 | GHSA-c859-jr93-m5j4, GHSA-cf2h-pxjq-68xw, GHSA-hqmv-qgp3-jx75 |

- minimatch: 同じメジャー版内で、公開済みかつOSVで脆弱性のない修正版を確認できませんでした（0.xは同じマイナー版内）。手動対応が必要です。

| 検証 | 結果 |
| --- | --- |
| 依存関係のインストール | failure |
| OSV再診断 | skipped |
| ESLint | skipped |
| 型検査 | skipped |
| テスト | skipped |
| externalのビルド | skipped |
| internalのビルド | skipped |

[実行ログ](https://github.com/TMed-IT/auth/actions/runs/47780221420)

このPRの変更に対する検証はPR作成前に上記のActions実行内で行っています。自動マージは行いません。
