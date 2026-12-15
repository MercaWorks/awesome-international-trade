# 国際貿易の実務に役立つ資料とツール

[English](README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **日本語** · [Français](README.fr.md) · [繁體中文](README.zh-TW.md)

メーカー、商社、輸出業者向けに、市場の選定や取引先の開拓から、見積もり、受注、出荷までの各段階で使える資料をまとめました。

## 目的別の使い方

- **カナダ市場を調べる** — 「[市場調査と貿易統計](#市場調査と貿易統計)」で対象商品の輸入額の推移を確認し、「[販売先と仕入先](#販売先と仕入先)」のカナダ輸入業者データベースで候補企業を探します。過去の輸入実績だけで現在の需要を判断することはできません。
- **展示会に出展するか決める** — 「[展示会](#展示会)」から候補を2件選び、開催年と来場者層を確認します。出展者名簿では、販売代理店の候補と競合他社を分けて整理します。
- **注文書を照合する** — 「[見積書と注文書](#見積書と注文書)」を参考に、見積もりが千個当たり、注文書が一個当たりの価格なら、通貨、価格の基準単位、見積書の版を確認します。分納の場合は「[梱包と出荷書類](#梱包と出荷書類)」を参照し、出荷ごとに箱数を照合します。

## 目次

- [市場調査と貿易統計](#市場調査と貿易統計)
- [展示会](#展示会)
- [販売先と仕入先](#販売先と仕入先)
- [企業情報の確認](#企業情報の確認)
- [関税と貿易条件](#関税と貿易条件)
- [見積書と注文書](#見積書と注文書)
- [梱包と出荷書類](#梱包と出荷書類)
- [決済と貿易金融](#決済と貿易金融)
- [顧客管理と基幹業務](#顧客管理と基幹業務)
- [AI を使った業務](#ai-を使った業務)

> GitHub の表示がある項目はリポジトリやリンク集です。アカウント、有料サービス、外部 API が必要なツールもあります。試用時には架空のデータを使い、顧客の書類や非公開の取引条件を外部サービスに送信しないでください。

## 市場調査と貿易統計

- [UN Comtrade](https://comtrade.un.org/en/) — 商品別の輸入実績を国、年、貿易相手別に比較できます。集計値から個別の買い手を特定することはできません。
- [World Integrated Trade Solution](https://wits.worldbank.org/) — 世界銀行の国別データで、輸出の集中度、主要な貿易相手、関税を比較できます。
- [Country Commercial Guides](https://www.trade.gov/country-commercial-guides) — 現地の流通経路や市場参入の方法を米国の輸出業者の視点から解説しています。
- [UN Comtrade for Python](https://github.com/uncomtrade/comtradeapicall) · `GitHub` — Comtrade API と pandas で定期的な比較分析を行えます。利用上限は API のエンドポイントと契約プランによって異なります。

## 展示会

- [AUMA Fair Finder](https://www.auma.de/en/find-your-fair/) — ドイツをはじめ世界各地の見本市を業種、開催地、日程で絞り込めます。
- [FKM](https://www.fkm.de/en/) — 出展費用を比較する際に、監査を受けた見本市の出展者数と来場者数を確認できます。
- [Taiwan International Tradeshows](https://www.taiwantradeshows.com.tw/en_US/index.html) — 台湾の展示会を探し、各主催者の来場者向け案内や出展要項を確認できます。
- [Fastener Fair Global](https://www.fastenerfair.com/global/en-gb.html) — シュトゥットガルトで開催される締結・固定技術専門展の公式ディレクトリです。
- [Awesome Trade Shows](https://github.com/LensmorOfficial/awesome-trade-shows) · `GitHub` — 工作機械、板金加工、包装など、分野ごとに展示会を探せます。
- [Trade Show Calendar](https://github.com/LensmorOfficial/trade-show-calendar) · `GitHub` — CSV や JSON から展示会カレンダーを試作できます。過去の開催分も含むため、開催年、会場、日程は主催者にご確認ください。
- [Exhibitor Intelligence Playbook](https://github.com/LensmorOfficial/exhibitor-intelligence-playbook) · `GitHub` — 事前調査、ブースでの見込み客の選別、会期後のフォロー担当の割り振りに役立つ手引きです。
- [Trade Show Exhibitor Data](https://github.com/mawagnerwork-star/trade-show-exhibitor-data) · `GitHub` — FABTECH を含む3件の展示会の CSV サンプルでデータの取り込みを試せます。名簿全体は含まれていません。

## 販売先と仕入先

- [Canadian Importers Database](https://ised-isde.canada.ca/site/ised/en/research-and-business-intelligence/canadian-importers-database) — 商品、都市、原産国からカナダの主要輸入業者を検索できます。連絡する前にデータの対象期間を確認しましょう。
- [ImportYeti](https://www.importyeti.com/) — 輸送記録から供給関係を調べられます。荷受人が仲介業者の場合もあります。
- [Taiwantrade](https://www.taiwantrade.com/home.html) — 商品情報と企業プロフィールから台湾のメーカーや輸出業者を絞り込めます。
- [Taiwan Association of Machinery Industry](https://www.tami.org/) — 機械設備や部品の種類から台湾の供給業者を探せます。
- [CLE Members Directory](https://github.com/YusuffGems/CLE_Member_Directory) · `GitHub` — インドの皮革輸出業者名簿をコミュニティが再構築したものです。商品や所在地で検索できます。会員資格は協議会にご確認ください。
- [Foreign Trade Lead Generation](https://github.com/Lowlp86/awesome-waimao-kaifa-kehu) · `GitHub` — 新規顧客の開拓経路、見込み客の調査ツール、フォロー方法を比較した中国語のガイドです。

## 企業情報の確認

- [GLEIF LEI Search](https://search.gleif.org/) — 取引主体識別子（LEI）がある場合に、法人名と登記上の住所を照合できます。
- [Awesome Taiwan Business Data](https://github.com/lun916/awesome-taiwan-business-data) · `GitHub` — 台湾の企業登記や工場登録の情報源をたどり、工場の運営主体を確認できます。
- [US Consolidated Screening List](https://www.trade.gov/consolidated-screening-list) — 米国政府機関のリストを横断検索できます。一致の可能性がある場合は、発行機関の情報を確認してください。

## 関税と貿易条件

- [Harmonized System dataset](https://github.com/datasets/harmonized-system) · `GitHub` — 品目コードの検索に使える対照表です。見積もりの前に HS の改訂版と仕向地の関税率表を確認してください。
- [Access2Markets](https://trade.ec.europa.eu/access-to-markets/en/home) — EU のポータルが扱う貿易ルートについて、関税、原産地規則、製品要件を調べられます。
- [US Harmonized Tariff Schedule](https://hts.usitc.gov/) — 米国の輸入関税率表を品名や関税番号で検索し、各類の注を確認できます。
- [UK Trade Tariff](https://www.gov.uk/trade-tariff) — 英国の商品コード、輸入関税、付加価値税率を調べられます。
- [ICC Incoterms® rules](https://iccwbo.org/business-solutions/incoterms-rules/) — 適用する規則、指定地、版を取引先と取り決める際に参考になる国際商業会議所の概要です。完全版の出版物は別売りです。

## 見積書と注文書

- [Pro Forma Invoice](https://www.trade.gov/pro-forma-invoice) — 米国の輸出ガイドにある記載項目の一覧を使い、プロフォーマインボイスを発行する前に見積内容を確認できます。
- [TradeKit Lite](https://github.com/liaobin98/TradeKit-Lite) · `GitHub` — ブラウザで二言語併記の見積書、契約書、出荷書類を作成できます。下書きはブラウザに保存され、オンラインの AI 入力は任意です。
- [Odoo sales workflows](https://github.com/OCA/sale-workflow) · `GitHub` — 見積番号の採番や受注内容の改訂管理に使えるコミュニティ製モジュールです。使用中の Odoo のバージョンに合うブランチを選んでください。
- [Odoo purchasing workflows](https://github.com/OCA/purchase-workflow) · `GitHub` — 発注書の明細ごとに指定された納入予定日に合わせて入荷処理を分割できる拡張機能があります。

## 梱包と出荷書類

- [Common Export Documents](https://www.trade.gov/common-export-documents) — 米国からの輸出を例に、商業送り状、梱包明細書、航空運送状、船荷証券の用途を比較できます。
- [Trade Pipeline](https://github.com/Dangooy/trade-pipeline-skill) · `GitHub` — Python のコマンドラインツールやエージェントで、一つの受注データから見積書、仮送り状、商業送り状、梱包明細書を作成できます。
- [3D Bin Container Packing](https://github.com/skjolber/3d-bin-container-packing) · `GitHub` — 直方体の荷物をコンテナにどう配置できるか試算する Java ライブラリです。実際の積載条件は別途確認してください。
- [Logistics and Supply Chain Resources](https://github.com/danielrosehill/Logistics-And-Supply-Chain-Resources) · `GitHub` — パレットへの積み付け、倉庫管理、貨物輸送に役立つツール集です。

## 決済と貿易金融

- [Methods of Payment](https://www.trade.gov/methods-payment) — 前払い、信用状、荷為替取立て、オープンアカウント、委託販売を比較できます。
- [Trade Finance Guide](https://www.trade.gov/report/trade-finance-guide) — 輸出に必要な運転資金、信用保険、ファクタリングを解説しています。制度の例は主に米国の輸出業者向けです。

## 顧客管理と基幹業務

- [Foreign Trade Workbench](https://github.com/xiaoouj/foreign-trade-workbench) · `GitHub` — 自社サーバーで運用できる中国語画面の CRM です。引き合いの追跡と二言語併記の書類に対応しています。
- [Foreign Trade](https://github.com/zhangjiabao271-web/foreign-trade) · `GitHub` — 商社が見積もりの改訂履歴、仕入れ、分割出荷、入金消込をどう関連付けるかを確認できます。
- [ERPNext](https://github.com/frappe/erpnext) · `GitHub` — 在庫、販売、購買、会計を一元管理できるシステムです。
- [EXIM for ERPNext](https://github.com/finbyz/exim) · `GitHub` — 輸出書類、信用状、為替予約の管理に使える ERPNext の拡張機能です。

## AI を使った業務

- [Tianji Skills](https://github.com/Dangooy/tianji-skills) · `GitHub` — 締結部品や座金を例に、見積依頼から商業送り状と梱包明細書の照合までの手順を追えます。
- [Superleads](https://github.com/fleixweb/superleads) · `GitHub` — 販売代理店を調査し、出典のある企業情報と確認が必要な候補情報を区別できます。
- [Trade Show Skills](https://github.com/LensmorOfficial/trade-show-skills) · `GitHub` — 出展と来場のみの場合を比較し、予算案と展示会後のフォロー計画を作成できます。
- [Conference Booth Report](https://github.com/Proofbound/conference-booth-report) · `GitHub` — ブースの写真を撮影時刻でまとめて報告書を作成します。会場図で社名を照合し、写真の利用許可も確認してください。
- [EximAgent CLI](https://github.com/EximAgent/cli) · `GitHub` — 端末から輸入業者検索をプレビューできます。ログインが必要で、検索の実行を確定するとクレジットを消費します。

---

MercaWorks が編集しています。[資料の推薦やリンク切れの報告はこちら](CONTRIBUTING.md)。内容を再利用する前に、各提供元のライセンスと利用規約をご確認ください。
