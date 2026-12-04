---
title: "Keyoxideを使おう"
description: "hydrogen Advent Calender 2026 day4"
pubDate: "2026-12-05T00:12"
tags: ["hydrogen Advent Calender 2026", "OpenPGP", "Keyoxide"]
---

この記事は[hydrogen Advent Calender 2026](https://adventar.org/calendars/12728)の4日目の記事です。

## KeybaseとKeyoxide

OpenPGP鍵を利用してアカウント証明を行うサービスとしてKeybaseが存在する。これ自体は優れたサービスではあるのだが、OpenPGP鍵があくまでもKeybaseアカウントと各種サービスの紐づけ用でしかないため、Keybaseのサイトを見ない限りアカウント証明を確認することができないという問題点がある。また、秘密鍵をアップロードできるため真正性についても難癖をつける余地が残ってしまう。

今回紹介するKeyoxideは、鍵の自己署名に付されたnotation(注釈)情報を利用することでこれらの問題を解決している。

## Keyoxideによるアカウント証明

KeyoxideにOpenPGP鍵を登録する手順は極めて単純で、OpenPGPのkeyserverに公開鍵をアップロードするだけでよい。アカウント証明情報は`https://keyoxide.org/<登録した鍵のfingerprint>`で確認できる。

では、実際にGitHubのアカウント証明を追加してみよう。GitHubにログインしてGistを作成しよう。

![Gistを作成する図](gist.png)

ファイル名には`proof.md`を指定し、内容は`openpgp4fpr:<登録した鍵のfingerprint>`としてPublic gistを作成する。

この時作成したGistのURL(https://gist.github.com/ユーザー名/XXXXXXXXXX)を控えておこう。

次に、`gpg --edit-key <fingerprint>`を実行して対話モードに入る。

`notation`コマンドを実行すると、注釈の入力を求められるので`proof@ariadne.id=<先ほどのGistのURL>`と入力しよう。パスワードを入力したら`save`コマンドを入力して保存し、OpenPGPのkeyserverについ先ほど変更した自分の公開鍵をアップロードすると作業は一旦おしまいである。

あとは、Keyoxideのページを開きなおすとアカウント証明がしっかりと行われていることが見て取れるはずだ。

この仕組みの利点は、Keyoxideのページを見ずともOpenPGP鍵のnotation情報を見ればだれでもアカウント証明の検証を行えるという点だ。また、アカウント証明したいサービスにアップロードすべき情報が50文字にも満たない文字列であるため、多種多様なサービスにこの手法を展開できるというメリットもある。

実際に、Keyoxideは極めて多くのサービスにおけるアカウント証明に対応している。

![Keyoxideにより証明可能なサービス一覧の一部](provables.png)

なお、Keyoxide自体はKeybase同様に独自アカウントによる証明も可能である。また、KeyoxideはCodebergにおいてAGPL-3.0の下公開されているFLOSSである。
