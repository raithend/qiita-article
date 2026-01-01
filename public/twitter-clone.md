---
title: 【ハンズオン】Next.js 16 × Ruby on Rails 8 × SupabaseでTwitterクローンアプリを作成！【完全無料】
tags:
  - ''
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---
# 概要
初心者向けに、Next.js 16, Ruby on Rails 8, Supabaseなどの技術を使用して、Twitterクローンアプリを作成します。
詳細としては、以下の技術を使用します。
**フロントエンド**
React 19, Next.js 16, Tailwind CSS 4, shadcn/ui, Radix UI

**バックエンド**
Ruby on Rails 8

**データベース、ストレージ**
Supabase

**認証**
Supabase Auth

**デプロイ**
Vercel, Render

こちらで開発した内容は、以下のGitHubリポジトリにて公開しております。
[フロントエンド](https://github.com/raithend/twitter-clone-frontend)
[バックエンド](https://github.com/raithend/twitter-clone-backend)


# はじめに
初めまして！竹下と申します！
普段はReact, Next.js, Python, Ruby on Railsなどを使用してアプリを開発しております。
また、[Blackbuck](https://blackbuck.jp)という生物図鑑アプリを開発しております。

# フロントエンド開発
## Next.jsインストール
まず、フロントエンド開発を行います。
ローカルの好きな場所で、Next.jsプロジェクトを立ち上げます。
Next.js 16のインストールにはNode.jsが20.9以上のバージョンが必要なので、インストールが済んでいない方は以下のサイトからインストールしてください。
[Node.js公式サイト](https://nodejs.org/ja)

ローカルの好きな場所でターミナルを開き、以下のコマンドを実行してNext.jsをインストールします。

```bash
npx create-next-app@latest
```

すると、以下のようなメッセージが表示されます（作成するアプリ名を"twitter-clone-frontend"としました）。

```bash
✔ What is your project named? … twitter-clone-frontend
✔ Would you like to use the recommended Next.js defaults? › Yes, use recommended defaults
Creating a new Next.js app in ${your-local-directory}/twitter-clone-frontend

Using npm.

Initializing project with template: app-tw 


Installing dependencies:
- next
- react
- react-dom

Installing devDependencies:
- @tailwindcss/postcss
- @types/node
- @types/react
- @types/react-dom
- eslint
- eslint-config-next
- tailwindcss
- typescript


added 425 packages, and audited 426 packages in 50s

174 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

Generating route types...
✓ Types generated successfully

Success! Created twitter-clone-frontend at ${your-local-directory}/twitter-clone-frontend
```

これで、Next.jsのプロジェクトが作成されました。

以下のコマンドを実行することで、Next.jsアプリが実際に動作する事を確かめられます。
```bash
npm run dev
```
こうすると、以下のメッセージが表示されます。
```bash

> twitter-clone-frontend@0.1.0 dev
> next dev

▲ Next.js 16.1.1 (Turbopack)
- Local:         http://localhost:3000
- Network:       http://<your-ip-address>:3000

✓ Starting...
✓ Ready in 528ms
 GET / 200 in 1474ms (compile: 1416ms, render: 58ms)
 GET / 200 in 50ms (compile: 1807µs, render: 48ms)
 GET / 200 in 33ms (compile: 1628µs, render: 31ms)
 GET / 200 in 136ms (compile: 75ms, render: 62ms)
```

"npm run dev"コマンドを実行する事で、Next.jsのサーバーが起動しています。
サーバーの起動を停止させるには、`Ctrl + C`（Windows/Linux）または `Cmd + C`（macOS）を押します。

create-next-appコマンドを実行することで、作成されたNext.jsのプロジェクトはGitリポジトリとなっています。
作成された内容を一旦GitHubにpushしたいと思います。
GitHubに適当な名前でフロントエンド用リポジトリを作成します。
私はローカルのプロジェクトと合わせて"twitter-clone-frontend"としました。
その後以下のようなコマンドでgit commit, git pushを行います。

```bash
git add .
git commit -m "Next.jsプロジェクトを新規作成した"
git branch -M main
git remote add origin https://github.com/<your-github-username>/twitter-clone-frontend.git
git push -u origin main

```

これでGitHubのリポジトリにNext.jsのプロジェクトが追加されるはずですので、確認してみてください。

# バックエンド開発
## Ruby on Railsインストール
