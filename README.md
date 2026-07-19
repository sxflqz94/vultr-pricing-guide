# Vultr 料金を完全解説：Cloud Compute／High Frequency／Optimized Cloud／Bare Metal全プラン比較、東京DC有り・無料クレジットGet手順・月$2.50から始めるコスパの取り方まで（初心者向け）

先週、友人が「VPS一台、月数千円で試せるいいところない？」と聞いてきた。日本語UIで円決済の国内VPSを勧めるか迷ったけど、彼は開発者で、時間課金でサーバーを作っては捨てる運用に慣れている。私が答えたのは一言、Vultr だった。この記事では、その時に彼に話した **vultr 料金** の全体像を、実際のプラン表と一緒に整理していく。

**Vultr とは**、米国発のクラウド型VPS／ベアメタル事業者で、時間単位の従量課金・初期費用ゼロ・世界30以上のデータセンター（東京NRT1・NRT2、大阪を含む）を提供するプラットフォームだ。最安プランは月$2.50から。👉 [Vultrの全プランと現在の料金を確認する](https://www.vultr.com/?ref=9738262-9J)

## Vultr 料金の全体構造：何が違うのかを先に押さえる

Vultr の料金体系は大きく3つの柱で出来ている。

1. **Cloud Compute**（共有vCPU）：低価格帯。Regular／High Performance／High Frequencyの3シリーズ。
2. **Optimized Cloud Compute**（専有vCPU）：性能安定。General／CPU／Memory／Storage Optimizedの4シリーズ。
3. **Bare Metal・Cloud GPU**：物理占有サーバーとAI向けGPUインスタンス。

各カテ.pgゴリは「CPU世代＋ストレージ種別＋専有/共有」で値段が決まる。下に具体例を挙げる。Regular Performance の $5 プランは、1 vCPU／1GB RAM／25GB SSD／1TB帯域。これが個人のブログやお試し環境なら十分足りる。同じ $5 でも High Frequency には届かない。その代わり High Frequency の最安 $6 プランは、3GHz+のXeonとNVMe SSDを搭載していて、体感で「サクサク動く」違いが出る。👇

> **ざっくり一言**：とにかく安く試したいなら Regular、速さが欲しいなら High Frequency／High Performance、本番ワークロードなら Optimized Cloud Compute、AI学習なら Cloud GPU。これが Vultr 料金を選ぶときの基本ルート。

## Cloud Compute の料金表（共有vCPU・最安帯）

Regular Performance は前世代Intel CPU＋通常SSD。High Performance は新型AMD EPYCまたはIntel Xeon＋NVMe。High Frequency は3GHz+のXeon＋NVMe。

| プラン | vCPU | メモリ | ストレージ | 帯域 | 月額 | 時間額 | 購入 |
|---|---|---|---|---|---|---|---|
| Regular（IPv6限定） | 1 | 0.5GB | 10GB SSD | 0.5TB | $2.50 | $0.004/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 1 | 0.5GB | 10GB SSD | 0.5TB | $3.50 | $0.005/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 1 | 1GB | 25GB SSD | 1TB | $5 | $0.007/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 1 | 2GB | 55GB SSD | 2TB | $10 | $0.015/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 2 | 2GB | 65GB SSD | 3TB | $15 | $0.022/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 2 | 4GB | 80GB SSD | 3TB | $20 | $0.030/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 4 | 8GB | 160GB SSD | 4TB | $40 | $0.060/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 6 | 16GB | 320GB SSD | 5TB | $80 | $0.119/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 8 | 32GB | 640GB SSD | 6TB | $160 | $0.238/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 16 | 64GB | 1280GB SSD | 10TB | $320 | $0.476/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Regular | 24 | 96GB | 1600GB SSD | 15TB | $640 | $0.952/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance（AMD/Intel） | 1 | 1GB | 25GB NVMe | 2TB | $6 | $0.009/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 1 | 2GB | 50GB NVMe | 3TB | $12 | $0.018/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 2 | 2GB | 60GB NVMe | 4TB | $18 | $0.027/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 2 | 4GB | 100GB NVMe | 5TB | $24 | $0.036/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 4 | 8GB | 180GB NVMe | 6TB | $48 | $0.071/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 4 | 12GB | 260GB NVMe | 7TB | $72 | $0.107/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 8 | 16GB | 350GB NVMe | 8TB | $96 | $0.143/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Performance | 12 | 24GB | 500GB NVMe | 12TB | $144 | $0.214/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 1 | 1GB | 32GB NVMe | 1TB | $6 | $0.009/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 1 | 2GB | 64GB NVMe | 2TB | $12 | $0.018/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 2 | 2GB | 80GB NVMe | 3TB | $18 | $0.027/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 2 | 4GB | 128GB NVMe | 3TB | $24 | $0.036/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 3 | 8GB | 256GB NVMe | 4TB | $48 | $0.071/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 4 | 16GB | 384GB NVMe | 5TB | $96 | $0.143/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 6 | 24GB | 448GB NVMe | 6TB | $144 | $0.214/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 8 | 32GB | 512GB NVMe | 7TB | $192 | $0.286/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| High Frequency | 12 | 48GB | 768GB NVMe | 8TB | $256 | $0.381/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |

> **ざっくり一言**：$5と$6で迷ったら$6のHigh PerformanceかHigh Frequencyにする。差は$1/月だが、NVMeと新型CPUの体感差は大きい。

## Optimized Cloud Compute の料金表（専有vCPU・本番向き）

これらのVMは全 vCPU が専有。性能のブレが少なく、本番ワークロードに向く。

| プラン（タイプ） | vCPU | メモリ | ストレージ | 帯域 | 月額 | 時間額 | 購入 |
|---|---|---|---|---|---|---|---|
| General Purpose | 1 | 4GB | 30GB NVMe | 4TB | $30 | $0.045/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 2 | 8GB | 50GB NVMe | 5TB | $60 | $0.089/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 4 | 16GB | 80GB NVMe | 6TB | $120 | $0.179/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 8 | 32GB | 160GB NVMe | 7TB | $240 | $0.357/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 16 | 64GB | 320GB NVMe | 8TB | $480 | $0.714/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 24 | 96GB | 480GB NVMe | 9TB | $720 | $1.071/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 32 | 128GB | 640GB NVMe | 9TB | $960 | $1.429/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 40 | 160GB | 768GB NVMe | 10TB | $1,200 | $1.786/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 64 | 192GB | 960GB NVMe | 11TB | $1,920 | $2.857/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| General Purpose | 96 | 256GB | 1280GB NVMe | 12TB | $3,840 | $5.714/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| CPU Optimized | 1 | 2GB | 25GB NVMe | 4TB | $28 | $0.042/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| CPU Optimized | 2 | 4GB | 50GB NVMe | 5TB | $40 | $0.060/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| CPU Optimized | 4 | 8GB | 75GB NVMe | 6TB | $80 | $0.119/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| CPU Optimized | 8 | 16GB | 150GB NVMe | 7TB | $160 | $0.238/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| CPU Optimized | 16 | 32GB | 300GB NVMe | 8TB | $320 | $0.476/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Memory Optimized | 1 | 8GB | 50GB NVMe | 5TB | $40 | $0.060/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Memory Optimized | 2 | 16GB | 100GB NVMe | 6TB | $80 | $0.119/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Memory Optimized | 4 | 32GB | 200GB NVMe | 8TB | $160 | $0.238/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Memory Optimized | 8 | 64GB | 400GB NVMe | 9TB | $320 | $0.476/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Memory Optimized | 16 | 128GB | 800GB NVMe | 10TB | $640 | $0.952/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 1 | 8GB | 150GB NVMe | 4TB | $75 | $0.112/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 2 | 16GB | 320GB NVMe | 6TB | $125 | $0.186/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 4 | 32GB | 640GB NVMe | 7TB | $250 | $0.372/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 8 | 64GB | 1280GB NVMe | 8TB | $500 | $0.744/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 16 | 128GB | 2560GB NVMe | 9TB | $1,000 | $1.488/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |
| Storage Optimized | 32 | 256GB | 5760GB NVMe | 12TB | $2,000 | $2.976/hr |  [このプランを選ぶ](https://www.vultr.com/?ref=9738262-9J) |

実は私が一番よく使うのは General Purpose の $60 プラン（2vCPU／8GB）。Eコマースサイト1本ならこれで十分回る。CPU Optimized はCI/CDや動画エンコード、Memory Optimized はMySQL／Memcached、Storage Optimized はCassandraやMongoDBのような大容量ストレージ要件向け。用途で選ぶと外さない。👉 [VultrのOptimized Cloud Compute全プランを確認する](https://www.vultr.com/?ref=9738262-9J)

## Bare Metal と Cloud GPU の料金（物理占有・AI向き）

Bare Metal は仮想化レイヤなしの物理サーバー。初期費用ゼロで時間課金できる「実質専用サーバー」。公式の Bare Metal 製品ページによると $120/月〜。Cloud GPU は NVIDIA GH200 / H100 / HGX A100 / L40S / A100 PCIe などをラインナップ。

| タイプ | 構成例 | 月額 | 購入 |
|---|---|---|---|
| Bare Metal（スターター） | 入門構成 | $120/月〜 |  [Bare Metalプランを見る](https://www.vultr.com/?ref=9738262-9J) |
| Bare Metal（ミドル） | 中規模構成 | $185/月〜 |  [Bare Metalプランを見る](https://www.vultr.com/?ref=9738262-9J) |
| Bare Metal（ハイ） | 高性能構成 | $295/月〜 |  [Bare Metalプランを見る](https://www.vultr.com/?ref=9738262-9J) |
| Cloud GPU NVIDIA GH200 | 1GPU／96GB GPU RAM／72vCPU／480GB RAM | $2,913/月 |  [Cloud GPUを見る](https://www.vultr.com/?ref=9738262-9J) |
| Cloud GPU NVIDIA H100 | 8GPU／640GB GPU RAM／224vCPU／2048GB RAM | $13,432/月 |  [Cloud GPUを見る](https://www.vultr.com/?ref=9738262-9J) |

ただし、Bare Metal の人気プランは売り切れがち。見つけたら即決するのがコツ。👉 [Bare Metal在庫と料金を今すぐ確認](https://www.vultr.com/?ref=9738262-9J)

## Vultr の評判と信頼できる数字

信頼性を数字で確認しておこう。Vultr は SLA 100% を公式にうたっている。また日本では東京NRT1・NRT2、大阪の3拠点でDCを提供しており、2026年3月に開設されたNRT2ではNVMe SSD全プラン対応・旧SSD比でディスクI/Oが最大3倍高速化している（VPS比較サイト vpshikaku.com の報告による）。

ユーザー評価は平台によって割れる。G2 のレビューでは「デプロイが速い」「料金が透明で分かりやすい」という肯定的な意見が目立つ一方、Trustpilot では「サポートの応答に不満」という否定的な声も散見される。Redditの r/VPS や Hacker News では「数年使っているが安定している」という長期ユーザーの声が複数上がっており、コアな開発者層からの支持は厚い。

> **ざっくり一言**：料金と速度の良さは本物。ただしサポートに期待しすぎないこと。自分で解決できる層に最も合う。

## Vultr の登録から最初のサーバー立ち上げまで（5ステップ）

登録手順を順番に。紹介リンク経由で進めると、新規アカウントに無料クレジットが付与される。

1. **紹介リンクからアカウント作成**：👉 [Vultrの新規登録画面を開く](https://www.vultr.com/?ref=9738262-9J) メールアドレス・パスワードを入力し、本人確認メールをクリック。
2. **支払い方法の登録**：クレジットカード／PayPal／Alipay から選択。カードは為替交換手数料が通常2.2%かかる点に注意。
3. **無料クレジットの確認**：登録直後に管理画面の Billing タブでクレジット残高を確認。紹介経由だと最大 $100〜$300 分が付与されるケースがある。
4. **サーバーのデプロイ**：Products → Cloud Compute → サーバータイプ（Regular／High Performance／High Frequency）→ リージョン（東京NRT1／NRT2／大阪）→ プランを選択 → Deploy。
5. **IPとrootパスワードを受け取る**：デプロイ完了後、Overview にIP・ユーザー名・初期パスワードが表示される。SSHで接続して完了。

👉 [登録して $100 分の無料クレジットを受け取る](https://www.vultr.com/?ref=9738262-9J)

## Vultr 料金を左右する4つの変動要因

### 為替とカード手数料

料金はドル建て。クレジットカード払いだと為替＋交換手数料（通常2.2%）が上乗せされる。円安時は割高感が強くなる。

### 転送量課金

1アカウントにつき毎月2TBの無料枠。各サーバー契約ごとにもTB単位の無料枠が付く。超過分は $0.01/GB。実運用ではまず超えない。

### ストレージ追加

Block Storage は HDD が最安、NVMe も選べる。Snapshot は $0.05/GB/月。Object Storage は Backblaze との提携で Backblaze⇔Vultr 間の通信費が無料になる。

### データセンターによる在庫差

東京・大阪DCでも、タイミングによって使えるインスタンスが限られる。ベアメタルはとくに売り切れやすい。複数DCを横並びで確認する癖をつけるとよい。

## 料金以外で押さえておくべき機能

Vultr は単なるVPSではなく、クラウド3条件（揮発性・冗長性・拡張性）を満たす。主な付加機能を並べる：

- **DBaaS**：MySQL／PostgreSQL／Valkey／Kafka。最安 $15/月〜（1vCPU／1GB／32GB、レプリカなし）。
- **Kubernetes Engine（VKE）**：コントロールプレーン無料。AWS等は通常 $70/月〜かかる点と比べると大きい。
- **Object Storage**：S3互換。
- **Load Balancer**：$10/月。Firewall機能統合。
- **DDoS Protection**：Cloud Compute向け。検出後60秒以内にトラフィックを緩和ファームへ迂回。
- **VPC**：リージョン内プライベートネットワーク。
- **簡単インストール**：WordPress／LAMP／Docker等のワンクリックデプロイ。

> **ざっくり一言**：VPSの値段でクラウド機能が付いてくる。これが Vultr 料金 の本当のコスパの良さ。

## どのプランを選ぶか：用途別の目安

| 用途 | おすすめ | 月額目安 |
|---|---|---|
| 個人ブログ・お試し | Regular $5（1vCPU／1GB） | $5 |
| 小規模Webアプリ | High Frequency $12（1vCPU／2GB） | $12 |
| Eコマース・本番Web | Optimized General Purpose $60（2vCPU／8GB） | $60 |
| CI/CD・エンコード | CPU Optimized $40（2vCPU／4GB） | $40 |
| MySQL・キャッシュ | Memory Optimized $80（2vCPU／16GB） | $80 |
| 大容量DB（MongoDB等） | Storage Optimized $125（2vCPU／16GB／320GB） | $125 |
| AI学習・推論 | Cloud GPU GH200 | $2,913 |

## Vultr 料金 に関するよくある質問（FAQ）

**Q1. Vultr に日本（東京）のデータセンターはありますか？**
はい。東京NRT1・NRT2の2拠点と大阪DCを提供しています。2026年3月開設のNRT2はNVMe SSD全プラン対応で、旧SSD比ディスクI/O最大3倍。地域レベルでの冗長性も国内で取れます。

**Q2. Vultr の料金は円で払えますか？**
できません。料金はドル建てで、クレジットカードやPayPalで支払うと為替＋交換手数料（通常2.2%）が影響します。日本在住なら消費税も別途加算されます。

**Q3. 無料クレジットは本当に貰えますか？**
はい。紹介リンク経由で新規登録すると、アカウントにプロモーションクレジットが付与されます。金額は時期によって変動し、最大 $100〜$300 のケースが報告されています。👉 [今すぐクレジット付きで登録する](https://www.vultr.com/?ref=9738262-9J)

**Q4. 転送量を多く使うと課金されますか？**
1アカウントあたり毎月2TBの無料枠＋各サーバー契約ごとの無料枠があります。超過分は $0.01/GB。実運用ではまず超えませんが、動画配信など大量トラフィックを流す場合は試算を。

**Q5. 管理画面は日本語ですか？**
いいえ、英語UIです。Chromeの翻訳プラグイン等を使うのが現実的な対策。ただしメニュー構成はシンプルで、簡単な英語なら迷うことは少ないです。

**Q6. ベアメタルは常に使えますか？**
いいえ。コスパが良いため売り切れが頻発します。在庫があれば即確保、ダメなら最寄りのOptimized Cloud Computeで代替するのが定石です。

**Q7. Vultr と DigitalOcean はどっちが安いですか？**
DigitalOcean の最安VMは $4/月（1vCPU／1GB／25GB／1TB）。Vultr は $2.50/月（IPv6限定）〜 $5/月（同構成）。同構成で比較すると Vultr の方が安め。👉 [両者の最新料金を比較する](https://www.vultr.com/?ref=9738262-9J)

## まとめ：Vultr 料金 を選ぶときの判断基準

Vultr は「安い・速い・時間課金・東京DC有り・クラウド機能付き」という組み合わせで、同価格帯に並ぶVPS事業者の中で頭一つ抜けている。ただし管理画面は英語、料金はドル建て、サポートは薄め。これらを受け入れられるかどうかが分かれ目だ。

最後に、判断の軸を3つだけ残しておく。低予算で試すなら Regular $5、速さを求めるなら High Frequency $12、本番なら Optimized Cloud Compute General Purpose $60。この3プランから始めれば、Vultr 料金 の全体像を迷わず掴めるはず。

👉 [Vultrの全プランと最新料金を公式で確認する](https://www.vultr.com/?ref=9738262-9J)
