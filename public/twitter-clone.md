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

## Twitter風の画面作成
続いて、Twitter風の画面やレイアウトとするために、[shadcn/ui](https://ui.shadcn.com/)というサイトのコンポーネントをインストールします。
このサイトから、一旦Avatar, Button, Card, Dialog, Input, Labelの６つのコンポーネントをインストールします。
ターミナルから以下のコマンドを実行してください。

```bash
npx shadcn@latest add avatar button card dialog input label
```

そうすると、以下のようなメッセージが出力されます。
"You need to create a components.json file to add components. Proceed?"という質問には"yes"と、"Which color would you like to use as the base color?"という質問には"Neutral"と回答しました。

```bash
✔ You need to create a components.json file to add components. Proceed? … yes
✔ Preflight checks.
✔ Verifying framework. Found Next.js.
✔ Validating Tailwind CSS config. Found v4.
✔ Validating import alias.
✔ Which color would you like to use as the base color? › Neutral
✔ Writing components.json.
✔ Checking registry.
✔ Updating CSS variables in app/globals.css
✔ Installing dependencies.
✔ Created 7 files:
  - components/ui/avatar.tsx
  - components/ui/button.tsx
  - components/ui/card.tsx
  - components/ui/dialog.tsx
  - components/ui/input.tsx
  - components/ui/label.tsx
  - lib/utils.ts

```

これにより、componets/uiディレクトリないにコンポーネントに対応する６つのファイルが、libディレクトリないに"utils.ts"ファイルが作成されました。
加えて、コンポーネントに必要な複数のライブラリが追加されました。

これらを使用して、Twitter風のホーム画面を作成していきます。

まず、shadcnのCardコンポーネントを使用して、Twitter風の投稿カードを作成します。
app/page.tsxの内容を以下の内容に書き換えてください。

```app/page.tsx
import Image from "next/image";
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";
import { Avatar, AvatarImage, AvatarFallback } from "@/components/ui/avatar";
import { Label } from "@/components/ui/label";
import { MessageCircle, Heart } from "lucide-react";

export default function Home() {
  return (
    <div className="w-2xl">
      <Card>
        <CardHeader>
          <div className="flex items-center gap-2">
            <Avatar className="size-12">
              <AvatarImage src="https://i.pravatar.cc" alt="user" />
              <AvatarFallback>U</AvatarFallback>
            </Avatar>
            <div>
              <Label>@test_user</Label>
              <Label>テストユーザー</Label>
            </div>
            <CardDescription>2時間前</CardDescription>
          </div>
        </CardHeader>
        <CardContent>
          <p>
            Twitter風の投稿カード
          </p>
          
          {/* 画像（オプション） */}
          <Image
            src="https://picsum.photos/seed/twitter-clone/600/400"
            alt="投稿画像"
            width={600}
            height={400}
            className="w-full h-auto"
          />
        </CardContent>
        <CardFooter>
          <div className="flex gap-6">
            <MessageCircle className="size-5" />
            <span className="text-sm">12</span>
            <Heart className="size-5" />
            <span className="text-sm">24</span>
          </div>
        </CardFooter>
      </Card>
    </div>
  );
}
```

これでTwitter風の投稿カードの原型ができました。
簡単に説明します。
<Image>は、Next.jsが提供している画像を最適化してくれるコンポーネントです。
[Image Component](https://nextjs.org/docs/app/api-reference/components/image)
<Card>, <Avatar>, <Label>は、shadcn/uiが提供しているコンポーネントです。
<MessageCircle>, <Heart>は、Reactアプリケーション用のアイコンライブラリであるLucide Reactが提供するコンポーネントです。
[Lucide React](https://lucide.dev/guide/packages/lucide-react)
"className="で記述されている内容は、Tailwind CSSで定義されているCSSのクラスです。
[Tailwind CSS](https://tailwindcss.com/)



# バックエンド開発
## Ruby on Railsインストール
