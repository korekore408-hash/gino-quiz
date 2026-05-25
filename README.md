# 技能士検定 Quiz App

ダイカスト・成形・鍛造・表面処理の技能士検定対策Webアプリ（Next.js）

---

## デプロイ手順

### 1. GitHubにリポジトリを作成してプッシュ

```bash
# このフォルダで実行
git init
git add .
git commit -m "Initial commit"

# GitHubで新しいリポジトリを作成後
git remote add origin https://github.com/あなたのユーザー名/skill-quiz-app.git
git push -u origin main
```

---

### 2. Anthropic APIキーを取得

1. https://console.anthropic.com/ にアクセス
2. アカウントを作成してログイン
3. 「API Keys」→「Create Key」でキーを発行
4. `sk-ant-...` で始まる文字列をコピー

---

### 3. Vercelにデプロイ

1. https://vercel.com/ にアクセスしてGitHubでログイン
2. 「Add New Project」→ GitHubリポジトリを選択
3. **「Environment Variables」に以下を追加：**

   | Name | Value |
   |------|-------|
   | `ANTHROPIC_API_KEY` | `sk-ant-xxxxxx...` |

4. 「Deploy」ボタンを押す
5. 数分後に `https://あなたのアプリ名.vercel.app` でアクセス可能に！

---

## ローカルで試す場合

```bash
# Node.js (v18以上) が必要
npm install

# .env.local を作成
cp .env.local.example .env.local
# .env.local にAPIキーを記入

npm run dev
# → http://localhost:3000 でアクセス
```

---

## 機能

- **4分野対応**: ダイカスト / 成形 / 鍛造 / 表面処理
- **1級・2級**: 級別に出題
- **2モード**: 過去問バンク（無料）/ AI生成（APIキー必要）
- **計算問題**: 🔢バッジ付きで識別
- **解説**: 詳細解説 + 間違えやすいポイント
- **履歴**: セッションごとの正答率・所要時間を記録

---

## コスト目安

| 使い方 | コスト |
|--------|--------|
| 過去問バンクモードのみ | **完全無料** |
| AI生成モード（1回10問） | 約 $0.003〜0.01（1円以下） |
| AI生成モードを毎日10回 | 月 **50〜100円程度** |
