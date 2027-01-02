# RaiseChat 技術スタック

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0 |
| 作成日・公式資料の確認日 | 2027-01-02（日本時間） |
| 状態 | **確定**（2027-01-02。オーナーの決定と3回の相互レビューを反映。環境構築・実装・AWS での実測は [8章](#8-実測の記録) に追記する） |

## 1. 目的と決まっていること

技術スタックは、アプリを作り、動かし、確かめるために使う道具の組み合わせ。RaiseChat の開発とテストを、同じ版と手順で始められるようにする。

- **DB は PostgreSQL 18.7。** 開発・テストでは Debian 13 の `postgres:18.7-trixie` を使う。画面の Node.js イメージも Debian 13 にそろえる。
- **開発は Docker Compose に統一する。** Compose は複数のコンテナ（道具ごとの実行環境）をまとめて動かす仕組み。サーバー、画面、DB、S3Mock、Mailpit を `compose.yaml` で動かす。Java 25、Gradle、FFmpeg / ffprobe はサーバーの中、Node.js 26、npm、Vite 8 は画面の中に置く。Windows 側は Docker Desktop、Git、編集用の道具、確認用ブラウザーを使う。
- Spring Boot 4.2 系を土台に、Spring Security でログインと権限、Spring WebSocket と STOMP で配信を扱う。素の WebSocket を使う（SockJS は入れない）。初期配信はサーバー1台のメモリで行う。添付本体は AWS S3、ローカルでは S3Mock に置く。確認メールは開発の Mailpit で受け取る。Redis と Spring Cache は AWS の確認を終えた後、手元で試す。
- 作る機能は講義1枚目、順番は講義3枚目を参考にした機能定義書4章に従う。最初に環境と CI を用意し、認証と【追加】A-05 を一緒に作る。チャンネルの投稿より前に、ワークスペース・所属・オーナー判定と招待のサーバー側を作る。ほかの追加機能は機能定義書の順に進める。 [要件定義書8章](requirements.md#8-講義の資料との違い)・[機能定義書4章](features.md#4-作る順番)

## 2. 採用技術と版の根拠

以下の公式資料と配布情報は **2027-01-02** に確認した。オーナーが決めた技術・配置をもとに、表の修正版を環境構築の出発点とする。部品やイメージを組み合わせた実行結果は [8章](#8-実測の記録) に残す。終了日を確認したものは表に書き、ほかの部品の固定の終了日は未確認。

### 2.1 実行環境と Docker イメージ

Docker Official Images の Temurin・Node.js・PostgreSQL と、各開発元が配る S3Mock・Mailpit・Playwright を使う。版を指定したタグは `compose.yaml` と Dockerfile（イメージの作り方を書くファイル）に置く。環境構築では実際に取れたイメージの digest（中身の識別子）も記録し、同じ中身が必要なところは digest まで固定する。

Node.js と PostgreSQL の土台に選んだ Debian 13（trixie）の通常サポートは **2028-08-09** まで、長期サポート（LTS）は **2030-06-30** まで。LTS では対応する CPU の種類が減る。データを入れる前から trixie を使い、将来 DB の土台を更新するときは、文字の照合順序の変化と索引（検索を速くする目印）の作り直しが必要かを確かめる。 [Debian 13 の期限](https://www.debian.org/releases/trixie/)・[PostgreSQL 18 の照合](https://www.postgresql.org/docs/18/collation.html)

| 技術と役目 | 版・タグ・備考 | 公式の根拠 |
| --- | --- | --- |
| Docker Desktop / Engine / Compose | Windows で確認した Desktop **4.97.0**、Engine クライアント・サーバー **29.9.2**、Compose **5.6.1**。Linux コンテナを使う | [Desktop](https://docs.docker.com/desktop/release-notes/#4970)・[Engine](https://docs.docker.com/engine/release-notes/29/)・[Compose](https://github.com/docker/compose/releases/tag/v5.6.1) |
| Windows 側の道具 | 手元で確認した PowerShell **7.7.1**、Git for Windows **2.56.1.windows.1**、Google Chrome **159.0.8154.113**。Chrome の最新版は動作確認の時点で見直す | [PowerShell](https://github.com/PowerShell/PowerShell/releases/tag/v7.7.1)・[Git](https://github.com/git-for-windows/git/releases/tag/v2.56.1.windows.1)・[Chrome の安定版](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html) |
| Java 25 LTS | Eclipse Temurin JDK **25.0.5.1+2**。開発・CI のサーバーベースは `eclipse-temurin:25.0.5.1_2-jdk-resolute`（Ubuntu 26.04 LTS）。AWS の実行イメージも同じ Java・OS 系列で組む。Temurin 25 は少なくとも2033年9月までの配布予定 | [JDK 配布](https://github.com/adoptium/temurin25-binaries/releases/tag/jdk-25.0.5.1%2B2)・[公式タグ一覧](https://raw.githubusercontent.com/docker-library/official-images/master/library/eclipse-temurin)・[Adoptium の期限](https://adoptium.net/support/) |
| Gradle Wrapper | **9.9.4**。Java 25 上で動くのは Gradle 9.1.0 以降。Wrapper（指定版を起動する同梱スクリプト）の `backend/gradle/wrapper/gradle-wrapper.properties` に配布版と照合用の値を置く。Java toolchain で使用 JDK を25にそろえる | [配布](https://gradle.org/releases/)・[Java 対応表](https://docs.gradle.org/current/userguide/compatibility.html)・[Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) |
| Node.js / npm | **26.15.1 LTS / 11.21.3**（同梱）。`node:26.15.1-trixie`。配布一覧の digest は `sha256:92161bd46fb90ae229ff170d73c37f231bb152f52d2264b72b8ac5d00c760f21`。Node.js 26 は2029-04-30終了予定 | [Node.js の配布](https://nodejs.org/en/blog/release/v26.15.1)・[npm の同梱版](https://raw.githubusercontent.com/nodejs/node/v26.15.1/deps/npm/package.json)・[タグ一覧](https://raw.githubusercontent.com/docker-library/official-images/master/library/node)・[終了の予定](https://github.com/nodejs/Release/blob/main/schedule.json) |
| PostgreSQL | **18.7**、`postgres:18.7-trixie`。配布一覧の digest は `sha256:6ffe8a1f493d046f17c6ba72238347d9b9c63bf90d1dd385ecee394942eaf8bc`。PostgreSQL 18 は2030-11-14まで公式サポート予定。RDS の標準サポートは18系が2031-02-28、18.7 が2028-03-31まで | [18.7](https://www.postgresql.org/docs/release/18.7/)・[公式タグ一覧](https://raw.githubusercontent.com/docker-library/official-images/master/library/postgres)・[本体の期限](https://www.postgresql.org/support/versioning/)・[RDS の期限](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html) |
| S3Mock | **5.2.3**、`adobe/s3mock:5.2.3`。S3 を手元でまねる | [Adobe のリリース](https://github.com/adobe/S3Mock/releases/tag/5.2.3)・[配布タグ](https://hub.docker.com/r/adobe/s3mock/tags?name=5.2.3) |
| Mailpit | **1.35.1**、`axllent/mailpit:v1.35.1`。開発中のメールを受け取る | [開発元のリリース](https://github.com/axllent/mailpit/releases/tag/v1.35.1)・[配布タグ](https://hub.docker.com/r/axllent/mailpit/tags?name=v1.35.1)・[Docker 手順](https://mailpit.axllent.org/docs/install/docker/) |
| Playwright | **1.66.1**、`mcr.microsoft.com/playwright:v1.66.1-noble`（Ubuntu 24.04 LTS）。イメージにブラウザーが入る。テスト本体 `@playwright/test` は `e2e/package-lock.json` から同版を入れる。指定ブラウザーは Chromium **161.0.8219.4**、Firefox **162.0.1**、WebKit **27.2** | [配布](https://github.com/microsoft/playwright/releases/tag/v1.66.1)・[公式 Docker ガイド](https://playwright.dev/docs/docker)・[配布レジストリのタグ一覧](https://mcr.microsoft.com/v2/playwright/tags/list)・[同梱ブラウザー](https://raw.githubusercontent.com/microsoft/playwright/v1.66.1/packages/playwright-core/browsers.json) |

### 2.2 サーバー・DB の部品

Spring Boot の BOM は、一緒に使う部品の版をそろえる一覧。下の管理対象は原則そのまま使う。Gradle の `backend/build.gradle.kts` に Spring Boot と BOM を指定し、部品の解決結果を依存一覧で確認する。BOM の対象外は版を明示する。

| 技術と役目 | 採用する版・備考 | 公式の根拠 |
| --- | --- | --- |
| Spring Boot | **4.2.1**。Java 17〜27、Gradle 8.14 以上の8系または9系の対応範囲に入る。公開の小系列は最低12か月のサポート方針。4.2系の確定終了日は未確認 | [4.2.1 配布](https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1)・[動作条件](https://docs.spring.io/spring-boot/system-requirements.html)・[サポート方針](https://spring.io/support-policy/)・[4.2.1 の BOM](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.1/spring-boot-dependencies-4.2.1.pom) |
| Spring Framework / WebSocket / Mail | **7.1.1**（Spring MVC、`spring-websocket`、`spring-messaging`、メールを呼ぶ `spring-context-support`）。Boot の各 starter（目的ごとに必要な部品をまとめて入れる組）は **4.2.1**。Jakarta Mail API **2.1.5**、Eclipse Angus Mail **2.0.5**、組み込み Tomcat **11.0.30** | [Boot 管理表](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)・[Framework 7.1.1](https://github.com/spring-projects/spring-framework/releases/tag/v7.1.1)・[Boot のメール](https://docs.spring.io/spring-boot/reference/io/email.html) |
| Spring Security / JWT | Security **7.2.1**。自分のサーバーで発行する JWT は Security の `spring-security-oauth2-jose` が使う **Nimbus JOSE + JWT 10.9.1** で発行・検証する案。採用時に Gradle の解決結果を確認する | [Security](https://github.com/spring-projects/spring-security/releases/tag/7.2.1)・[JWT の資料](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)・[JOSE の配布 POM](https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-oauth2-jose/7.2.1/spring-security-oauth2-jose-7.2.1.pom)・[Nimbus 10.9.1](https://repo.maven.apache.org/maven2/com/nimbusds/nimbus-jose-jwt/10.9.1/) |
| STOMP | 通信の約束は **1.2**。クライアントの版は2.3に記載 | [STOMP 1.2 仕様](https://stomp.github.io/stomp-specification-1.2.html)・[Spring の STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html) |
| PostgreSQL JDBC / jOOQ 無料版 | Java と DB をつなぐ `org.postgresql:postgresql` **42.7.15**、SQL を組み立てる `org.jooq` **3.21.10**。jOOQ 3.21 無料版の DB 対応表の下限は18、JDK は21以上。生成プラグインと実行用 jOOQ を同じ版にし、生成にも同じ JDBC を使う | [Boot 管理表](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)・[JDBC](https://jdbc.postgresql.org/download/)・[jOOQ の DB 対応](https://www.jooq.org/download/support-matrix)・[JDK 対応](https://www.jooq.org/download/support-matrix-jdk)・[jOOQ 配布](https://github.com/jOOQ/jOOQ/releases/tag/version-3.21.10) |
| Flyway Community | DB の変更履歴を管理する `flyway-core` と `flyway-database-postgresql` は **12.11.0**。公開されている **13.15.0** より、まず Boot 管理版でそろえる。Boot 4 系では起動時に Flyway を動かす設定が別の部品に分かれているため、サーバーの起動時に変更を適用する `spring-boot-starter-flyway` **4.2.1** も入れる。変更 SQL は `backend/src/main/resources/db/migration/` に置く | [Boot 管理表](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)・[Boot 4 への移行ガイド](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)・[起動時の DB 初期化](https://docs.spring.io/spring-boot/how-to/data-initialization.html)・[12.11.0 の PostgreSQL 対応](https://github.com/flyway/flyway/blob/flyway-12.11.0/documentation/Reference/Database%20Driver%20Reference/PostgreSQL%20Database.md)・[無料版](https://www.red-gate.com/products/flyway/community/)・[13.15.0](https://github.com/flyway/flyway/releases/tag/flyway-13.15.0) |
| コード生成用 Gradle プラグイン | jOOQ 公式の `org.jooq.jooq-codegen-gradle` **3.21.10** と Flyway の `org.flywaydb.flyway` **12.11.0**。各本体と同じ版を使う。Gradle のプラグイン取得先には Maven Central と Gradle Plugin Portal を使う。Gradle 9.9.4 上での適用と生成は環境構築で実測する | [jOOQ 公式手順](https://www.jooq.org/doc/latest/manual/code-generation/codegen-execution/codegen-gradle/)・[jOOQ 3.21.10 の Maven Central 配布](https://repo.maven.apache.org/maven2/org/jooq/jooq-codegen-gradle/3.21.10/)・[Flyway 12.11.0 の Gradle Plugin Portal 配布](https://plugins.gradle.org/plugin/org.flywaydb.flyway/12.11.0) |
| AWS SDK for Java v2 | S3 を操作する `software.amazon.awssdk:s3`。AWS の BOM を **2.61.10** に固定し、SDK 内の部品をそろえる | [AWS のリリース](https://github.com/aws/aws-sdk-java-v2/releases/tag/2.61.10)・[AWS の依存設定](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/setup-project-gradle.html) |
| JSON / HTTP API の仕様 | Jackson **3.1.9**（Boot BOM）。springdoc-openapi **3.3.1**（Boot 4.2系対応）で OpenAPI（HTTP の入口・項目・返事を機械でも読める仕様）を出す | [Boot 管理表](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)・[springdoc のリリース](https://github.com/springdoc/springdoc-openapi/releases/tag/v3.3.1)・[対応表](https://springdoc.org/#what-is-the-compatibility-matrix-of-springdoc-openapi-with-spring-boot) |
| Java のテスト | JUnit Jupiter **6.1.3**、Spring Boot Test **4.2.1**、Spring Test / MockMvc **7.1.1**（ブラウザーを立ち上げず API を確かめる）、Spring Security Test **7.2.1**。Testcontainers **2.0.5**（テストから使い捨ての Docker コンテナを動かす）。BOM 管理の Mockito **5.24.0**、AssertJ **3.27.7** | [4.2.1 の BOM](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.1/spring-boot-dependencies-4.2.1.pom)・[Boot のテスト](https://docs.spring.io/spring-boot/reference/testing/index.html)・[Testcontainers の PostgreSQL](https://java.testcontainers.org/modules/databases/postgres/) |

### 2.3 画面・テスト・品質の部品

画面の直接使う部品は `frontend/package.json` に修正版まで書き、間接的に使う部品は `package-lock.json` で固定する。E2E（ブラウザーから一通り操作するテスト）は `e2e/` の依存一覧とロックファイルで管理する。

| 技術と役目 | 採用する版・備考 | 公式の根拠 |
| --- | --- | --- |
| React / React DOM | **19.3.1** にそろえる。画面を描く部品 | [React のリリース](https://github.com/facebook/react/releases/tag/v19.3.1)・[React DOM 配布](https://registry.npmjs.org/react-dom/19.3.1) |
| Vite / React 用プラグイン | **8.4.6 / 6.4.0**。Node.js 26 と Vite 8 はプラグインの指定範囲に入る | [Vite 配布](https://registry.npmjs.org/vite/8.4.6)・[プラグイン配布](https://registry.npmjs.org/@vitejs%2fplugin-react/6.4.0)・[Vite の更新方針](https://vite.dev/releases) |
| TypeScript と型の定義 | **7.1.2**。画面用の型は `@types/react` **19.3.4**、`@types/react-dom` **19.3.0**、Node.js 用は `@types/node` **26.6.12**。型は値の種類の約束 | [TypeScript](https://registry.npmjs.org/typescript/7.1.2)・[React 型](https://registry.npmjs.org/@types%2freact/19.3.4)・[React DOM 型](https://registry.npmjs.org/@types%2freact-dom/19.3.0)・[Node.js 型](https://registry.npmjs.org/@types%2fnode/26.6.12) |
| Tailwind CSS / Vite 用プラグイン | **4.3.5 / 4.3.5**。画面の見た目を組む。Vite 8 は追加部品の指定範囲 | [リリース](https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5)・[プラグイン配布](https://registry.npmjs.org/@tailwindcss%2fvite/4.3.5) |
| Zustand / React Router | **5.1.1 / 8.5.5**。画面をまたぐ状態と行き先を管理。React 19.3.1 と Node.js 26.15.1 は、React Router の React 19.2.7 以上、Node.js 22.22.0 以上の条件を満たす | [Zustand 配布](https://registry.npmjs.org/zustand/5.1.1)・[React Router 配布](https://registry.npmjs.org/react-router/8.5.5) |
| `@stomp/stompjs` | **7.5.0**。ブラウザー標準の WebSocket 上で STOMP を使う | [公式リリース](https://github.com/stomp-js/stompjs/releases/tag/v7.5.0)・[公式ガイド](https://stomp-js.github.io/guide/stompjs/using-stompjs-v5.html) |
| Vitest / React Testing Library | **5.1.2 / 16.3.3**。画面のテストを動かし、表示や操作を確かめる。補助は `@testing-library/dom` **10.4.2**、`@testing-library/user-event` **14.6.15**、`jsdom` **31.3.0**（ブラウザーの画面構造を再現） | [Vitest](https://registry.npmjs.org/vitest/5.1.2)・[React 用](https://registry.npmjs.org/@testing-library%2freact/16.3.3)・[DOM 用](https://registry.npmjs.org/@testing-library%2fdom/10.4.2)・[操作用](https://registry.npmjs.org/@testing-library%2fuser-event/14.6.15)・[jsdom](https://registry.npmjs.org/jsdom/31.3.0) |
| Spotless / google-java-format | **8.12.0 / 2.0.0**。Java の書式をそろえる。生成したコードが入る `backend/src/generated/` は Spotless の `targetExclude("src/generated/**")` で対象から外し、手でも直さない。Java 25 の文法・Gradle との動作は環境構築で確認 | [Spotless 配布](https://plugins.gradle.org/plugin/com.diffplug.spotless/8.12.0)・[Spotless の除外設定](https://github.com/diffplug/spotless/tree/gradle/8.12.0/plugin-gradle)・[整形器のリリース](https://github.com/google/google-java-format/releases/tag/v2.0.0) |
| Prettier / Oxlint | **3.10.3 / 1.100.0**。Prettier は書式をそろえ、Oxlint は lint（コードの書き方のまちがい探し）を行う。値の型は `tsc -b` で確認する。Vite のひな形に合わせ、`tsconfig.json` から参照する `tsconfig.app.json` と `tsconfig.node.json` の `compilerOptions` に `noEmit: true` を設定し、JavaScript の出力を省いて型を確認する | [Prettier](https://registry.npmjs.org/prettier/3.10.3)・[Oxlint の配布](https://registry.npmjs.org/oxlint/1.100.0)・[Vite 8.4.6 のひな形](https://github.com/vitejs/vite/tree/v8.4.6/packages/create-vite/template-react-ts)・[TypeScript の設定ファイル間の参照](https://www.typescriptlang.org/docs/handbook/project-references.html) |
| GitHub Actions | GitHub 上で自動チェックを動かす。使用候補は checkout **7.0.1**、Dependency Review **5.0.1**、Gradle の Dependency Submission **6.5.0**。使うアクションはワークフローで対応するコミットに固定する。サービス本体と Dependabot 通知はプロジェクトで版を選ばない | [checkout](https://github.com/actions/checkout/releases/tag/v7.0.1)・[Dependency Review](https://github.com/actions/dependency-review-action/releases/tag/v5.0.1)・[Gradle Actions](https://github.com/gradle/actions/releases/tag/v6.5.0)・[Dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) |

2027-01-02 に、作業フォルダ外の Windows の使い捨てフォルダで TypeScript **7.1.2**・React **19.3.1** と一緒に Oxlint **1.100.0**、Biome **2.6.12** を入れて比較した。両方とも正しい `.ts`・`.tsx` が通り、`.ts` のデバッグ命令と `.tsx` の画像の説明漏れを検出した。書式を担当する Prettier と役割を分けやすく、React のルールを組み込んで使える Oxlint を採用する。ESLint **10.17.0** 本体はこの2種類のファイルを読めず、対応部品 typescript-eslint **8.79.0** も TypeScript 7.1.2 を対応範囲に含まないため、ESLint は候補にとどめる。 [Biome の対応言語](https://biomejs.dev/introduction/language-support/)・[Biome の配布](https://registry.npmjs.org/@biomejs%2fbiome/2.6.12)・[ESLint の配布](https://registry.npmjs.org/eslint/10.17.0)・[typescript-eslint の対応範囲](https://registry.npmjs.org/typescript-eslint/8.79.0)

`.oxlintrc.json` の `plugins` を書くと既定の一覧を上書きするため、`eslint`・`typescript`・`react`・`jsx-a11y` をすべて並べる。`oxc` などの組も使う場合は一覧に足す。`rules` では `react/rules-of-hooks` を名指しで `error` にする。`useState` などの Hooks（React で状態などを扱う関数）を条件分けの中で呼ぶまちがいを見つけたら、点検を失敗にする。 [Oxlint の設定](https://oxc.rs/docs/guide/usage/linter/config)・[組み込みルール](https://oxc.rs/docs/guide/usage/linter/plugins)・[React の Hooks ルール](https://oxc.rs/docs/guide/usage/linter/rules/react/rules-of-hooks)

### 2.4 PostgreSQL 18 の資料で読み直したこと

18.7 は本体・Docker・RDS の標準提供、jOOQ 3.21 と Flyway 12.11 の対応範囲が重なる版。PostgreSQL 19.0 は本体の最新版で、調査時点の RDS 標準提供表には18.7が載っている。RDS の対象リージョンで使える修正版は、インフラ構成のときに確認する。DB 設計書の `current` は確認日の19版を指すため、以下は18版の説明を基準にした。 [PostgreSQL の版と期限](https://www.postgresql.org/support/versioning/)・[RDS 版一覧](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html)・[PostgreSQL 18 マニュアル](https://www.postgresql.org/docs/18/)

| 見直した箇所 | PostgreSQL 18 の資料で確かめたこと | 18.7 の実 DB で測ること |
| --- | --- | --- |
| DB 設計 6.1　外部キー・索引・同時操作 | 外部キー（別の表に参照先があること）の確定時検査、`MATCH SIMPLE`、条件付き一意索引、行ロックの強さ、Read Committed と Repeatable Read の説明がある | 2つの接続で、外部キー確認が利用者行の `FOR NO KEY UPDATE`、`FOR UPDATE` とどう待ち合うかを測る。T09/T10 の相互参照、T18 の返信先、一意条件の競合、再接続の同じ時点の読み取りも確認する。 [制約](https://www.postgresql.org/docs/18/ddl-constraints.html)・[確定時の検査](https://www.postgresql.org/docs/18/sql-set-constraints.html)・[条件付き索引](https://www.postgresql.org/docs/18/indexes-partial.html)・[行ロック](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS)・[取引の分離](https://www.postgresql.org/docs/18/transaction-iso.html) |
| DB 設計 6.1・6.3　文字の比較 | `C` 照合（文字の比べ方）と DB の既定の並びを指定できる。UTF-8 と JSON の NUL 制限を18版にも確認した | `C` でのチャンネル名の重複判定、英字の大小、見た目が似た別の文字、既定の照合順序での画面の並び、NUL を入力時点で断ることを確認。DB の文字コード、照合の方式と設定を記録する。 [照合](https://www.postgresql.org/docs/18/collation.html)・[文字コード](https://www.postgresql.org/docs/18/multibyte.html)・[JSON](https://www.postgresql.org/docs/18/datatype-json.html) |
| DB 設計 6.3　検索 | `LIKE` で部分一致できる。`%`・`_`・逃がし文字を入力の文字として探す場合は、検索のための記号と区別する。拡張 `pg_trgm` は抽出できる3文字組がないと索引全体を読む場合がある | 通常の索引から始め、日本語1・2文字、半角英字の大小、記号、複数語、退会メンション、権限外0件の結果と実行時間・実行計画（DB が選んだ検索手順）を記録する。遅い場合に `pg_trgm` の効果を測り、RDS の拡張版と利用権限も確かめる。 [LIKE](https://www.postgresql.org/docs/18/functions-matching.html#FUNCTIONS-LIKE)・[pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html#PGTRGM-INDEX)・[RDS 拡張一覧](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html) |

### 2.5 FFmpeg / ffprobe

- サーバーの Temurin イメージと同じ Ubuntu 26.04（Resolute）の公式パッケージから、FFmpeg と ffprobe を一緒に入れる。確認した版は **FFmpeg 8.0.1 / ffprobe 8.0.1**、パッケージ版は **`7:8.0.1-3ubuntu2`**。開発・CI・AWS で同じ OS 系列とパッケージ版を使う。実イメージの版とビルド設定は8章に残す。 [Ubuntu の配布情報](https://packages.ubuntu.com/resolute/ffmpeg)・[Ubuntu のソース](https://launchpad.net/ubuntu/resolute/+source/ffmpeg/7:8.0.1-3ubuntu2)
- 配布先は `universe`（主にコミュニティが手入れする部品の集まり）。2027-01-02 時点で26.04向けの後続の一般更新・セキュリティ版は確認できず、確認した弱点情報には `needs-triage`（Ubuntu で影響を評価中）のものがあった。この表示だけでは採用版が影響を受けるかは未確定。Canonical が約束する `universe` の修正は Ubuntu Pro の ESM Apps（ソフトの長期更新）で提供される。環境構築と AWS への配置前に修正状況と入手経路を見直し、更新するときは3環境の固定をそろえる。 [Ubuntu の更新情報](https://ubuntu.com/security/notices?package=ffmpeg)・[Ubuntu の評価例](https://ubuntu.com/security/CVE-2026-155675)・[Ubuntu Pro の対象](https://ubuntu.com/security/esm)
- ffprobe には、MP4 の入れ物・映像と音の方式・長さ・大きさを JSON で返す機能が必要。FFmpeg には MP4 の読み書き、映像と音を保つ処理、位置情報を取り除く機能が必要。必要な場合に使う H.264 / AAC も含め、読み書きと利用条件を環境構築時に確認する。位置情報はファイル全体と映像・音の各部分を処理後に再検査する。FFmpeg / ffprobe は管理者権限のない利用者で起動し、入力はサーバー内の MP4 一時ファイルに限定する。子プロセス（Java が起動した別のプログラム）からネットワーク越しの読み書きを禁止し、時間とメモリを制限する。具体的な制限方法と許可する方式は詳細設計へ渡し、最新 Chrome で実際に再生して確かめる。 [ffprobe](https://ffmpeg.org/ffprobe.html)・[FFmpeg](https://ffmpeg.org/ffmpeg.html)
- FFmpeg 本体は基本が LGPL 2.1 以降。Ubuntu の通常ビルドは `--enable-gpl` を使い、H.264・H.265 の書き出し用の `libx264`・`libx265` を含む設定なので、GPL 2 以降の条件を確認する。追加ライブラリ用のビルドは `--enable-version3` で、GPL 3 以降の条件が適用される。Java からは別のプログラムとして起動する。イメージを配る場合は、実際に同梱する部品の著作権表示・ライセンス文・対応ソースの提供条件と、コーデック（映像や音の方式）の利用条件を配布前に確認する。 [FFmpeg 公式の利用条件](https://ffmpeg.org/legal.html)・[Ubuntu のビルド設定を含むソース](https://archive.ubuntu.com/ubuntu/pool/universe/f/ffmpeg/ffmpeg_8.0.1-3ubuntu2.debian.tar.xz)・[Ubuntu パッケージの著作権表記](https://changelogs.ubuntu.com/changelogs/pool/universe/f/ffmpeg/ffmpeg_8.0.1-3ubuntu2/copyright)

## 3. ローカル構成・ポート・フォルダ・変数名

### 3.1 Compose の構成

| サービス | 内容 |
| --- | --- |
| `backend` | サーバー。Temurin、Gradle Wrapper、FFmpeg / ffprobe。SQL は Docker 内の `db`、ファイルは `s3mock`、メールは `mailpit` にサービス名で接続する |
| `frontend` | 画面。Node.js、npm、Vite。HTTP API と WebSocket を `backend` へ中継する |
| `db`・`s3mock`・`mailpit` | DB、添付の保存先、開発用受信箱。起動順は準備ができたかを確かめて制御する。PostgreSQL 18 の保存用ボリューム（コンテナを作り直しても残る場所）は `/var/lib/postgresql` に付ける |
| `db-test`・`backend-test` | 統合テスト用。専用の Compose プロジェクトと `integration` プロファイル（必要なときに起動する組）を使う。`db-test` は `postgres:18.7-trixie`、PC 向けの公開ポートは付けない。`backend-test` はサーバーと同じ Dockerfile から作り、Gradle を1回実行して終了する |
| `db-codegen`・`backend-codegen` | jOOQ のコード生成用。`raisechat-codegen` プロジェクトの `codegen` プロファイルで、`db-test` と同じイメージの使い捨て DB を起動する。PC 向けの公開ポートは付けない。`backend-codegen` が空の DB に Flyway を適用し、jOOQ のコードを生成する |
| `playwright` | E2E 用。`network_mode: "service:frontend"` で画面とネットワークを共有し、`ipc: host` と `init: true` を付ける。Chromium の共有メモリ不足と、終了後に処理が残るのを防ぐ。 [Compose のサービス設定](https://docs.docker.com/reference/compose-file/services/)・[Playwright の Docker ガイド](https://playwright.dev/docs/docker) |

ソースを Windows の作業フォルダから開発コンテナに取り付ける。画面の `node_modules`、E2E の `node_modules`、サーバーの Gradle キャッシュはそれぞれ Docker の名前付きボリュームに置く。OS ごとに異なる実行部品や一時ファイルを Windows のソースと混ぜない。同じボリュームに古い依存が入っている場合も、ロックファイルが変わったら `npm ci` を再実行する。Gradle の各プロジェクトの作業キャッシュ・生成先も、同じソースを使う開発とテストで競合しないよう分ける。 [ソースを取り付ける方法](https://docs.docker.com/engine/storage/bind-mounts/)・[ボリューム](https://docs.docker.com/engine/storage/volumes/)・[PostgreSQL イメージ](https://hub.docker.com/_/postgres)・[起動順とヘルスチェック](https://docs.docker.com/compose/how-tos/startup-order/)

S3Mock の名前付きボリュームは `/s3mockroot` に付ける。`COM_ADOBE_TESTING_S3MOCK_STORE_ROOT` を同じ保存先にし、`COM_ADOBE_TESTING_S3MOCK_STORE_RETAIN_FILES_ON_EXIT` を有効にして停止後も残す。`COM_ADOBE_TESTING_S3MOCK_STORE_INITIAL_BUCKETS` ではサーバーが使うバケットを最初に用意する。開発データを消すと決めた場合は、DB と同じプロジェクトの S3Mock ボリュームも一緒に消す。添付の記録とファイル本体が同時に消えるようにする。 [S3Mock 5.2.3 の設定](https://github.com/adobe/S3Mock/blob/5.2.3/README.md)

### 3.2 ポート

ポートは通信の入口の番号。Windows に公開する入口はすべて **`127.0.0.1`** に付ける。左の2列が Windows から使う番号。Docker 内の番号は開発・E2E 共通で、コンテナ間の接続には右の列を使う。

| 使い道 | 開発の PC 側 | E2E の PC 側 | Docker 内 |
| --- | ---: | ---: | --- |
| 画面 | 5180 | 5181 | `frontend:5173` |
| サーバー | 8084 | 8085 | `backend:8080` |
| PostgreSQL | 5434 | 5435 | `db:5432` |
| S3Mock HTTP | 9094 | 9095 | `s3mock:9090` |
| Mailpit SMTP | 1027 | 1028 | `mailpit:1025` |
| Mailpit 受信箱 | 8027 | 8028 | `mailpit:8025` |

- 開発の入口は Windows の `http://127.0.0.1:5180`。Vite はコンテナ内の `0.0.0.0` で待ち受け、`strictPort` で番号が使えないときに止める。ブラウザーは同じ入口の `/api` と WebSocket の経路を使う。Vite の中継設定は項目ごとに書き、WebSocket に `ws: true`、両経路に `changeOrigin: false` を指定して宛先の Host を保つ。Origin（画面の入口を表す情報）は書き換えず、サーバーが許可する Origin を、その環境の公開元と同じ住所に限定する。 [Vite のサーバー設定](https://vite.dev/config/server-options.html#server-proxy)・[Docker の公開設定](https://docs.docker.com/engine/network/port-publishing/)
- Vite は接続元を中継する `xfwd` を使う。外から届いた転送用ヘッダー（通信に添える接続元などの情報）は中継側で取り除いてから付け直し、サーバーは信頼する中継役を通ったときだけその情報を使う。E2E の回数制限テストは、記録を共有しない専用の E2E 環境に分けて流す。1本のテストで使う回数が、他のテストのログインやメールに影響しないことを確認する。
- Playwright は `frontend` とネットワークを共有し、E2E の入口を `http://localhost:5173` にする。ブラウザーがローカルの安全な入口として扱うので、送信番号に使う `crypto.randomUUID()` が使える。E2E の API・メール内リンク・Cookie と CSRF・WebSocket の接続元をこの入口にそろえる。受信箱には `mailpit:8025` でつなぐ。Windows の 5181 は E2E の画面を手で調べる入口。メールリンクまで手で確認するときは、公開元と許可する Origin を `http://127.0.0.1:5181` にそろえた設定で起動し直す。同じホストの Cookie はポートだけでは分かれないため、Windows で開発と E2E を同時に見るときはブラウザーのプロファイル（ログイン状態などを分けて持つ利用者の切り替え）を分ける。 [ブラウザーで安全と見なす入口](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)・[送信番号に使うブラウザー機能](https://developer.mozilla.org/docs/Web/API/Crypto/randomUUID)
- 開発は `raisechat-dev`、E2E は `raisechat-e2e`、統合テストは `raisechat-it` を Compose のプロジェクト名にする。ネットワーク、DB、ボリューム、バケット、受信箱、架空のテストデータをそれぞれ分ける。ホストで同時に複数の E2E を流す場合は、プロジェクト名と公開ポートの両方を分ける。CI の E2E は内部接続だけで動かせるようにする。 [Compose のプロジェクト名](https://docs.docker.com/compose/how-tos/project-name/)・[Compose のネットワーク](https://docs.docker.com/compose/how-tos/networking/)

### 3.3 フォルダ

| 場所 | 入れるもの |
| --- | --- |
| `compose.yaml` | サービス、ポート、ネットワーク、ボリューム、起動条件 |
| `backend/`・`frontend/` | サーバーと画面のソース、Dockerfile、依存部品の設定 |
| `e2e/` | Playwright の設定、テスト、依存部品の一覧 |
| `docs/`・`.github/workflows/` | 設計書と CI / CD の定義 |

### 3.4 環境変数名

環境変数は、場所ごとの設定をプログラムに渡す仕組み。開発・E2E・統合・生成は、それぞれ `.env.dev`・`.env.e2e`・`.env.integration`・`.env.codegen` を `docker compose --env-file` で指定する。Compose の設定に値を入れ、必要な名前だけを各コンテナの `environment` に渡す。既存の `.gitignore` に従い、見本は値を含めず `.env.example` 1つにまとめる。画面へ配られる `VITE_*` に秘密を入れない。`VITE_DEV_PORT` はコンテナ内の **5173**。Windows の公開ポートは `RAISECHAT_FRONTEND_PORT`、Vite がサーバーへ中継する内部の住所は `RAISECHAT_VITE_PROXY_TARGET` で指定する。 [Compose の変数とファイル指定](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)

手元では `.env.example` を写してこの4ファイルを作り、各環境の接続先やポート、認証に使う架空の値を入れる。CI ではジョブの最初に、この見本から必要な設定ファイルを使い捨ての架空の値で作る。本物の秘密は使わない。

`AWS_ACCESS_KEY_ID` と `AWS_SECRET_ACCESS_KEY` には、手元で S3Mock に接続するための架空の値だけを渡す。AWS ではこの2つを設定せず、AWS SDK には実行環境の権限で認証情報を渡す。下表は構築時にそろえる名前。

| 渡す先 | 名前 |
| --- | --- |
| Compose | `COMPOSE_PROJECT_NAME`、`RAISECHAT_FRONTEND_PORT`、`RAISECHAT_BACKEND_PORT`、`RAISECHAT_POSTGRES_PORT`、`RAISECHAT_S3MOCK_PORT`、`RAISECHAT_MAILPIT_SMTP_PORT`、`RAISECHAT_MAILPIT_UI_PORT` |
| PostgreSQL | `POSTGRES_DB`、`POSTGRES_USER`、`POSTGRES_PASSWORD` |
| サーバーの起動と DB | `SPRING_PROFILES_ACTIVE`、`SERVER_PORT`、`SPRING_DATASOURCE_URL`、`SPRING_DATASOURCE_USERNAME`、`SPRING_DATASOURCE_PASSWORD` |
| サーバーの認証と公開元 | `RAISECHAT_JWT_SIGNING_KEY`、`RAISECHAT_PUBLIC_BASE_URL`、`RAISECHAT_COOKIE_SECURE` |
| サーバーの S3 接続 | `RAISECHAT_S3_ENDPOINT`、`RAISECHAT_S3_BUCKET`、`AWS_REGION`、`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY` |
| S3Mock の保存場所・保持・初期バケット | `COM_ADOBE_TESTING_S3MOCK_STORE_ROOT`、`COM_ADOBE_TESTING_S3MOCK_STORE_RETAIN_FILES_ON_EXIT`、`COM_ADOBE_TESTING_S3MOCK_STORE_INITIAL_BUCKETS` |
| サーバーのメール | `SPRING_MAIL_HOST`、`SPRING_MAIL_PORT`、`RAISECHAT_MAIL_FROM` |
| 画面の開発サーバー | `VITE_DEV_PORT`、`VITE_USE_POLLING`、`RAISECHAT_VITE_PROXY_TARGET` |
| E2E | `E2E_BASE_URL`、`E2E_MAILPIT_URL` |
| Testcontainers を使う場合 | `TESTCONTAINERS_HOST_OVERRIDE` |

## 4. Windows の環境構築手順

次の手順は、環境構築でファイルとコマンドをそろえてから実行する。PowerShell はリポジトリのルートから使う。Gradle と npm は Linux コンテナの中で動く。

1. Docker Desktop を Linux コンテナで起動し、`docker version`、`docker compose version`、`docker ps` で確認する。PC 側ポートは `Get-NetTCPConnection -State Listen` と、`netsh interface ipv4 show excludedportrange protocol=tcp`、`netsh interface ipv6 show excludedportrange protocol=tcp` で再確認する。既存の Hontomo 用の 3001、3310、5175、9091 は避ける。Git の改行は既存の `.gitattributes` に従い、Linux の `gradlew` は LF と実行権限を確認する。
2. Compose、Dockerfile、依存部品のロックファイル、環境ごとの設定を用意する。`docker compose --env-file .env.dev -p raisechat-dev config --quiet` で形式を確認し、`docker compose --env-file .env.dev -p raisechat-dev up -d db s3mock mailpit` で補助サービスを起動する。DB のヘルスチェック（使い始められるかの確認）は TCP で接続できることを見て、サーバーは DB と必要な補助サービスの準備後に動かす。
3. サーバーのイメージを `docker compose --env-file .env.dev -p raisechat-dev build backend` で作り、初回起動の前に `docker compose --env-file .env.dev -p raisechat-dev run --rm --no-deps backend ./gradlew --version` で JDK と Gradle を記録する。同じ構成で `java -version`、`ffmpeg -version`、`ffprobe -version`、`ffmpeg -buildconf` を確認する。画面は初回起動の前に `docker compose --env-file .env.dev -p raisechat-dev run --rm --no-deps frontend npm ci` で準備し、コンテナ内の `node -v` と `npm -v` を確認する。
4. DB の中から `psql` で `SHOW server_version` を確認する。アプリを起動する前に、[6.2](#62-実-db-と-e2e-の動かし方) の生成専用 DB へ Flyway の変更 SQL を適用し、jOOQ のコードを生成する。S3Mock ではバケット・保存・読み出し・削除と再起動後の保持を、Mailpit では架空の宛先への受信を確かめる。
5. `docker compose --env-file .env.dev -p raisechat-dev up -d backend frontend` でサーバーと画面を起動し、同じ設定・プロジェクト名を指定した `ps` で状態を確認する。サーバーは起動時に開発用 DB へ Flyway の変更 SQL を適用する。初回の起動後、適用履歴に最初の変更が成功として載っていることを確かめる。その後、`docker compose --env-file .env.dev -p raisechat-dev restart backend` で再起動し、適用履歴に追加の変更が入らないことを確かめる。初版ではこの再起動で、サーバーのコードを編集した後の Gradle の再ビルドも行う。Dockerfile や OS パッケージを変えたときはイメージを作り直す。Windows のフォルダを取り付ける開発では、初めから `VITE_USE_POLLING=true` で `server.watch.usePolling`（一定間隔で変更を見にいく設定）を有効にする。画面を編集し、表示更新までの時間と CPU の負荷を測る。負荷が大きければ WSL の Linux ファイル領域にソースを置く方法を試す。 [Vite の Windows / WSL2 ファイル監視](https://vite.dev/config/server-options.html#server-watch)
6. HTTP、Cookie と CSRF、WebSocket、メール内リンクを1つの入口で確かめる。次に [6章](#6-テストと品質ci) の統合テストと E2E を別のプロジェクトで実行し、最初の環境構築 PR で CI を流す。実測した版、起動コマンドと結果は [8章](#8-実測の記録) に残す。

日常の単体テストと品質チェックは、起動中のコンテナの中で動かす。起動中のサーバーの横で別コンテナを作って同じ Gradle キャッシュを同時に使うと、キャッシュの取り合いが起きるため、開発では `exec` を使う。 [Gradle の依存キャッシュ](https://docs.gradle.org/9.9.4/userguide/dependency_caching.html)

```powershell
docker compose --env-file .env.dev -p raisechat-dev exec backend ./gradlew test spotlessCheck
docker compose --env-file .env.dev -p raisechat-dev exec frontend npx --no-install vitest run
docker compose --env-file .env.dev -p raisechat-dev exec frontend npx --no-install tsc -b
docker compose --env-file .env.dev -p raisechat-dev exec frontend npx --no-install oxlint --deny-warnings src
docker compose --env-file .env.dev -p raisechat-dev exec frontend npx --no-install prettier --check src
```

## 5. 認証・配信・DB・ファイル・メールの役割

- **認証と権限。** Spring Security でパスワードをハッシュ化（元に戻せない形に変える）し、JWT（ログインの証明）を期限付きで HttpOnly Cookie に入れる。HttpOnly は画面のコードから読めなくし、CSRF 対策は別のサイトから勝手に操作されるのを防ぐ。毎回、JWT と端末ごとのログイン記録 T04 を見て、その操作が許可されているかをサーバーで確かめる。ログアウトはその端末、パスワード変更・再設定は全端末を無効にする。同じブラウザーで入り直す前のタブを見分ける細部は詳細設計へ渡す。AWS では HTTPS を使い、Cookie に必ず `Secure` を付ける。手元では HTTP / HTTPS に合わせ、環境ごとに設定を切り替える。接続元は信頼できる中継役からの情報をもとに判定する。
- **Cookie の JWT と CSRF。** Spring Security の Resource Server は、通常ヘッダー（HTTP の要求に添える情報）で送る認証トークンを読む仕組み。その標準の設定は、トークンが見つかった要求を CSRF の検査から外す。JWT を Cookie から受け取る操作には引き続き CSRF の検査がかかる構成を詳細設計で決める。有効なログイン Cookie があっても、CSRF の印を付けない変更要求が断られることをテストする。 [Spring Security 7.2.1 の設定処理](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/annotation/web/configurers/oauth2/server/resource/OAuth2ResourceServerConfigurer.java)・[Spring Security の CSRF 対策](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
- **配信。** WebSocket はつないだまま通知を配る通信、STOMP はその送り先を決める約束。接続・購読（受け取りの登録）・送信で本人と権限を確かめる。投稿など DB を変える操作は HTTP で受ける。取引の確定後、今も読める人へ配る。権限を失った接続への配信を止める。再接続は今の権限を見直し、DB 設計6.1・6.3に従って差分を読む。印が古い・使えないときは最新の一覧を取り直す。
- **DB。** Flyway で表を変更し、jOOQ で値を別に渡す SQL を組み立てる。入力した文字を SQL の命令に連結しない。ログインの失敗は、同じ接続元から15分に10回まで。DB 設計6.1・6.3のロック順と、T07 のパスワード失敗 → T06 の接続元 → 本処理中の T06 の宛先という順を守る。一般の回数制限はサーバーのメモリを使う。画面に返す DM 一覧の最終メッセージ時刻、差分の印、返信の件数などの形は詳細設計へ渡す。
- **添付と表示。** 本文1万文字、画像1枚20 MB、動画1本100 MB、添付10個・合計200 MB、アバター1枚5 MB をサーバーで検査する。画像は JPEG・PNG・GIF・WebP、動画は Chrome で再生できる方式を使った MP4 を受け付ける。中身を読み、位置情報を消してから閲覧できる状態にする。S3Mock は SDK の接続先とバケット名をパスに置く方式で使う。画面には S3 の住所を渡さず、サーバーがファイルや動画の一部分を返すたびに認可する。DB の確定後に S3 の削除を進める。マークダウンは生の HTML を通さず、リンクとメンションを機能定義に合わせて扱い、他人の画面で悪意あるコードが動かないようにする。 [F-09 添付](features/attachments.md#f-09-画像動画の添付)・[S3Mock の対応と制約](https://github.com/adobe/S3Mock/blob/5.2.3/README.md)
- **メール。** Spring Mail から SMTP（メールの受け渡しの約束）で Mailpit へ送り、架空の宛先と決めた公開元のリンクで確かめる。Mailpit の中継や外部への送信は設定しない。登録・再設定・変更の処理を確定した後で送信する。失敗後の扱いと送り直しは詳細設計へ渡す。メールアドレスやリンク、鍵をログやエラーに出さない。

## 6. テストと品質・CI

### 6.1 テストの分け方

| 種類 | 何を確かめるか |
| --- | --- |
| JUnit / MockMvc | ロジックと API の返事。入力、ログインの失敗と期限切れ、メールの使えないリンク、権限・CSRF、添付の個数・形式・大きさを確かめる |
| PostgreSQL 統合 | Flyway、jOOQ、DB の制約・照合・ロック・同時書き込み・検索。DB 固有の動きは PostgreSQL 18.7 で確かめる |
| Vitest / Testing Library | 実際に出る文言・状態・操作を利用者の目線で確かめる。通信や表示が完了する条件を待つ |
| Playwright E2E | 実際の画面とサーバー、DB、S3Mock、Mailpit を使って主な操作を確かめる。キック後のアクセスと配信停止・残存招待、添付の閲覧権限、メールによる確認など、機能ができたところから追加する |

N-18 に従い、先にテストを書き、未実装が理由で失敗するところを確認し、通してから整える。N-19 の4点は、①サーバーのテスト、②WebSocket の接続・購読・送信のテスト、③同じブラウザーの2つのタブで配信を確認、④サーバー再起動後に自動再接続して差分がそろうことの確認。①②は権限のない操作、切断、再接続失敗も対象にする。N-17 の横幅320px、日本語のエラー、最新の **Google Chrome** も確認する。Playwright 同梱 Chromium、Chrome、WebKit、実機は別々に記録する。 [機能定義書のテスト観点](features.md#37-テストの共通の観点)・[Playwright のブラウザー設定](https://playwright.dev/docs/browsers)

### 6.2 実 DB と E2E の動かし方

- **統合テストはテスト専用 Compose を標準にする。** `integrationTest` は環境構築時に作る Gradle の実 DB テスト用タスク。接続先は `db-test` に限定し、Flyway を適用した空の専用 DB にテストデータを作る。Windows から DB を直接公開せず、テスト側に Docker の管理口を渡さずに動かせる。起動、実行、専用ボリュームまで含めた片付けに同じプロジェクト名とプロファイルを指定する。 [Compose のプロファイルと片付け](https://docs.docker.com/compose/how-tos/profiles/)

  ```powershell
  docker compose --env-file .env.integration -p raisechat-it --profile integration up -d --wait db-test
  docker compose --env-file .env.integration -p raisechat-it --profile integration run --rm --no-deps backend-test ./gradlew integrationTest
  docker compose --env-file .env.integration -p raisechat-it --profile integration down -v
  ```

- **jOOQ のコード生成は新しい専用 DB で行う。** `generateJooq` は、環境構築時に用意する Gradle のまとめ役。Flyway の `flywayMigrate` で変更 SQL を適用し、その後 `jooqCodegen` で `backend/src/generated/jooq/` に出力する。この順番を Gradle のタスクの依存関係で指定する。生成したコードは表の変更と同じ PR で Git に入れる。`backend/build.gradle.kts` で `src/generated/jooq` を `main` の Java のソースに加える。`compileJava` は `jooqCodegen` から独立させ、Git の生成済みコードを使う。これで普段のコンパイルに DB 接続は要らない。 [jOOQ の Flyway 連携例](https://www.jooq.org/doc/3.21/manual/code-generation/codegen-execution/codegen-gradle/codegen-gradle-data-change-management/)

  ```powershell
  docker compose --env-file .env.codegen -p raisechat-codegen --profile codegen up -d --wait db-codegen
  docker compose --env-file .env.codegen -p raisechat-codegen --profile codegen run --rm --no-deps backend-codegen ./gradlew generateJooq
  docker compose --env-file .env.codegen -p raisechat-codegen --profile codegen down -v
  ```
- **Testcontainers はテスト自身に DB の起動・廃棄を任せたい場合の選択肢。** 使うテストでは `postgres:18.7-trixie` を指定し、テストが作った接続先を使う。Compose 用の接続先と併用しない。Docker の管理口を使える隔離した CI ジョブなどで試し、コンテナから動かす場合はテストが作る DB への経路も検証する。Docker Desktop の場合は公式手順の `TESTCONTAINERS_HOST_OVERRIDE` を確認する。 [Testcontainers の PostgreSQL](https://java.testcontainers.org/modules/databases/postgres/)・[コンテナ内で動かす公式手順](https://java.testcontainers.org/supported_docker_environment/continuous_integration/dind_patterns/)
- **E2E は専用 Compose で実行する。** `docker compose --env-file .env.e2e -p raisechat-e2e run --rm --no-deps frontend npm ci` で画面を準備し、`docker compose --env-file .env.e2e -p raisechat-e2e up -d --wait db s3mock mailpit backend frontend` でサービスを起動する。次に `docker compose --env-file .env.e2e -p raisechat-e2e run --rm --no-deps playwright npm ci`、`docker compose --env-file .env.e2e -p raisechat-e2e run --rm --no-deps playwright npx --no-install playwright test --project=chromium` を実行する。Playwright は起動中の `frontend` とネットワークを共有し、`e2e/` を作業場所にして、コンテナの削除後も結果を取り出せるよう出力先を取り付ける。メール・バケット・DB は架空データ専用。回数制限のテストは専用の E2E プロジェクトで流す。サーバー再起動の試験では外側の Windows や CI から E2E のサーバーだけを再起動し、ブラウザーが再接続することを確かめる。確認後の `down -v` はテスト専用プロジェクトの確認済みの名前だけに使う。
- **講義の最新 Chrome も確認する。** Windows では開発の入口を Chrome で開いて実際に操作する。自動化する場合は E2E の Linux x64 イメージに Google Chrome を追加し、Playwright の `channel: 'chrome'` を使う。Chrome の実際の版と報告時点の最新版かを記録する。ARM 環境は Windows 側の Chrome での確認も使う。 [Chrome を指定する方法](https://playwright.dev/docs/browsers#google-chrome--microsoft-edge)

### 6.3 PR ごとの確認と AWS への配置

1. GitHub Actions の Ubuntu 実行環境で、開発と同系統の Docker イメージから確認する。各ジョブの最初に、ソースを取得してから `.env.example` をもとに、そのジョブで使う `.env.*` ファイルを作る。接続先とポートを設定し、認証にはジョブ内だけで使う架空の値を入れる。本物の秘密は使わない。サーバーは `./gradlew spotlessCheck`、JUnit・MockMvc・実 DB テスト、ビルドを実行する。jOOQ は専用の空の PostgreSQL に Flyway を適用して生成し直し、`git status --porcelain -- backend/src/generated/jooq/` に更新・削除・未登録のファイルが出た場合は CI を止める。画面は `npm ci`、Prettier の書式確認、Oxlint の `.ts`・`.tsx` 点検、`tsc -b` の型確認、Vitest、ビルドを実行する。CI で OpenAPI の差分と代表的な返事を確認する。STOMP の接続・配信先・権限は詳細設計書に別表で書く。
2. E2E は機能がそろった経路から Chromium で実行する。未実装分は実測欄に記録する。依存部品は Dependabot と Dependency Review で確認し、重大な既知の弱点が新しく加わったときは PR の確認を止める。Gradle の依存一覧が GitHub の比較に入るかを確かめる。Docker イメージと OS パッケージの更新は公式の配布・セキュリティ情報と照らす。CI の権限はジョブで必要な範囲に絞る。
3. 環境構築の最初に実際に成功した CI のチェック名を、既設の `main` 保護ルールの必須条件に加える。差分は PR で確認し、Orca の別担当がレビューとセキュリティ点検を行う。CD は AWS デプロイ直前ごろに作り、`main` から `release` へのマージで動かす。AWS は本番用に組んだサーバーイメージと画面のビルド成果物を使い、RDS・S3・メールには AWS 側の設定で接続する。手動起動、マージと CD、動作確認、データも含めた片付けの順はインフラ構成で決める。

## 7. 引き継ぎ対応表と未決事項

### 7.1 要件定義書4章の対応

| 要件 | 技術スタックでの対応と次の確認先 |
| --- | --- |
| N-01・N-02 | [5章](#5-認証配信dbファイルメールの役割) の JWT・Cookie・CSRF、端末の記録とパスワード保存。JWT の期限と設定の細部は詳細設計へ |
| N-03・N-04 | [5章](#5-認証配信dbファイルメールの役割) の接続・購読・送信・各操作での認可。キック後や参加していない会話は実装のテストで確認 |
| N-05・N-06・N-07 | [5章](#5-認証配信dbファイルメールの役割) の本文・添付・形式の上限と検査。許可する MP4 内の方式は Chrome で測って詳細設計に反映 |
| N-08 | [5章](#5-認証配信dbファイルメールの役割) の T06/T07 と一般の回数制限。接続元と AWS の中継はインフラ、判定順・未決の値は詳細設計へ |
| N-09・N-10・N-11 | サーバー1台、同時10人を目安に測る。送信から表示まで、履歴1万件で最初の50件を出すまで、それぞれ約1秒が目安。[8章](#8-実測の記録) に条件と結果を書く |
| N-12 | [5章](#5-認証配信dbファイルメールの役割) の再接続と差分。編集・削除・リアクション・未読もそろうことを実装で確認 |
| N-13・N-14 | [5章](#5-認証配信dbファイルメールの役割) の jOOQ の値渡しとマークダウン表示。検索の記号と表示の検査も行う |
| N-15・N-16 | [5章](#5-認証配信dbファイルメールの役割) の添付検査・位置情報除去・秘密管理・メール、AWS の HTTPS |
| N-17 | [6章](#6-テストと品質ci) の320px、日本語のエラー、最新 Chrome |
| N-18 | [6章](#6-テストと品質ci) の TDD、正常系と異常系、実 DB と E2E |
| N-19 | [6章](#6-テストと品質ci) の講義の検証4点。異常系を含む |
| N-20 | 環境構築の最初から PR の CI を実行し、成功を `main` のマージ条件に加える |
| N-21 | AWS デプロイの直前に CD を作る。`main` から `release` へのマージがきっかけ |
| N-22 | インフラ構成で上限金額を試算し、予算通知を決める。AWS は確認の間だけ起動し、終了後は登録・DB・添付を含めて片付ける。デプロイ手順書に削除後の確認を入れる |
| N-23 | AWS はアプリの手前で利用者を絞る。登録を含む HTTP、WebSocket、メール内リンクが入口の制限と一緒に動くかをインフラ構成と AWS 確認で見る |

### 7.2 機能定義書と DB 設計書から受け取ったこと

| 元資料 | この設計で決めたこと・次に渡すこと |
| --- | --- |
| [機能定義書4章](features.md#4-作る順番) | 土台・CI → 認証と A-05 → WebSocket → ワークスペースと所属・招待の一部 → チャンネルの順を引き継ぐ。後のステップは同章の順 |
| [機能定義書7章](features.md#7-ほかの設計書への引き継ぎ) | 動画検査の実行場所と、開発用メール・S3 を決めた。API と STOMP の名前、古いタブの区別、未送信文、回数の値・判定順、アバターの絵の計算、添付の一時ファイルと仮置きの上限、動画の部分応答は詳細設計へ |
| [DB 設計書1.3](database-design.md#13-正本いちばん正しい元の分け方) | PostgreSQL 18.7 を決めた。表・つながり・保存期限は DB 設計書、RDS・S3・メール・バックアップの運用はインフラ構成で扱う |
| [DB 設計書6.1](database-design.md#61-鍵文字時刻とロック) | [2章](#2-採用技術と版の根拠) の18版資料を使い、ロック・照合順序・取引の分離を実 DB で確かめる |
| [DB 設計書6.3](database-design.md#63-投稿検索照合の進め方) | PostgreSQL 18.7 で送信・検索・二重送信防止・競合を確かめる。DM 一覧の最新時刻、再接続位置の印、返信件数とメール失敗の処理は詳細設計へ |

### 7.3 後で決めるもの

| 担当する工程 | 次に決めること・確かめ方 |
| --- | --- |
| 詳細設計と実装 | 画像の候補は Temurin 25 の Java ImageIO と追加部品。TwelveMonkeys は形式別の読み書き、metadata-extractor は情報を読む用途で確認する。JPEG・PNG・GIF・WebP の画像の向き、アニメーション、位置情報除去を試し、使う部品・版を決める。安全に読み書きできないものは断る。 [ImageIO](https://docs.oracle.com/en/java/javase/25/docs/api/java.desktop/javax/imageio/ImageIO.html)・[TwelveMonkeys](https://github.com/haraldk/TwelveMonkeys)・[metadata-extractor](https://github.com/drewnoakes/metadata-extractor) |
| 詳細設計と実装 | 絵文字は Unicode Emoji **18.0** の公式データを候補に、画面とサーバーで同じ範囲から標準絵文字1つを選べるようにする。肌色・複数文字の組と、キーボードで扱う入力補助を決める。マークダウンの部品と版、shadcn/ui の要否と版は対象の画面を作るときに確認する。 [Unicode Emoji](https://unicode.org/reports/tr51/)・[18.0のデータ](https://www.unicode.org/Public/18.0.0/emoji/emoji-test.txt)・[shadcn/ui](https://ui.shadcn.com/docs) |
| インフラ構成 | RDS のリージョン・修正版、費用上限と通知、利用者の制限、HTTPS の住所、メールの送り方、100 MB の動画と合計200 MB の添付を中継で扱えるか。例のデータは実利用者の情報を使わず、CD の順と OpenAPI 閲覧画面を AWS に置く必要性も確認 |
| インフラ構成 | **ECS Fargate**（AWS がコンテナを動かす仕組み）を前提に、タスクの CPU の種類（x86_64 / ARM64）をイメージのビルド対象とそろえる。 [Fargate のタスク設定](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html) |
| デプロイ手順書 | S3Mock では署名・期限・サイズを本物の S3 と同じように確かめられない。AWS で S3 の住所を直接開いても見られず、アプリ経由のみ認可どおり読めることを確認。片付け前にバケットを空にする手順を含める |

## 8. 実測の記録

確認日・担当・コマンドや操作・環境・結果を、実施した工程で書き足す。今回確認した PC のポートと配布情報は実行前の点検。2027-01-02 に Windows の Docker 29.9.2 / Compose 5.6.1 を確認し、[開発・E2E の12個のポート](#32-ポート) に TCP 待ち受けや IPv4 / IPv6 の予約との重複がなかった。[2.1](#21-実行環境と-docker-イメージ) のイメージ6種は、配布先から manifest（イメージの配布情報）を取得できた。

| 工程 | 実際に記録すること | 結果 |
| --- | --- | --- |
| 設計レビュー　画面の点検道具 | Windows と `node:26.15.1-trixie`（Linux x86_64）の Node.js 26.15.1 / npm 11.21.3。TypeScript 7.1.2 / React 19.3.1 の小さな試験 | Windows の Biome 2.6.12 と Oxlint 1.100.0、および Linux の Oxlint 1.100.0 で、正常な `.ts`・`.tsx` 各1件は終了コード0、規則違反の各1件をまとめた実行は終了コード1。型確認と Prettier も通過。使い捨てフォルダは削除済み |
| 環境構築　イメージと版 | イメージのタグ・digest・CPU の種類、JDK、Gradle、Node.js、npm、Spring Boot と依存の解決結果、PostgreSQL、FFmpeg / ffprobe の版・ビルド設定、Playwright と各ブラウザーの実際の版、各コマンドの終了結果 | 未実測 |
| 環境構築　起動と分離 | Vite 変更反映時間と監視方法、サーバー再起動、各ホスト・ポートからの接続、ボリュームの分離、Flyway の適用・再実行、jOOQ 生成、S3Mock・Mailpit、専用の統合テストと E2E、CI のチェック名と結果 | 未実測 |
| 環境構築　CI の型確認 | わざと型をまちがえた画面のコードで `tsc -b` が失敗し、CI が止まることを一度確かめる。型を直して同じ確認が通ることも記録する | 未実測 |
| 実装　DB と配信 | 外部キーと行ロックの待ち、照合順序、検索結果・速度・実行計画、同時10人と履歴1万件のときの表示時間、2タブの配信と再起動後再接続 | 未実測 |
| 実装　添付と画面 | 最新 Chrome の MP4 再生、動画の部分応答、画像の向き・GIF と WebP の動き、位置情報除去、失敗や停止後の一時ファイル、320px の表示。Chrome、同梱ブラウザー、実機の種類と所要時間 | 未実測 |
| AWS 確認 | RDS の版、S3 の直接閲覧拒否とアプリの認可、認証メールの到達・リンク、HTTPS・WebSocket・アプリの手前の制限、アップロード上限、費用と予算通知、停止・削除後にデータが残らないこと | 未実測 |
