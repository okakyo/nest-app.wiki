![Clean Architecture](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)


## Clean Architecture の特徴

### Clean Architecture の利点
#### フレームワーク独立
アーキテクチャは、ソフトウェアのライブラリに依存しない。フレームワークを道具として使うことを可能にし、システムはフレームワークの限定された制約に縛られない。
#### テスト可能
ビジネスルールは、UI、データベース、ウェブサーバー、その他外部の要素なしにテストできる。
#### UI独立
ビジネスルールの変更なしに、UIを置き換えられる。
#### データベース独立
OracleあるいはSQL Serverを、Mongo, BigTable, CouchDBあるいは他のものと交換することができる。ビジネスルールは、データベースに拘束されない。
#### 外部機能独立
ビジネスルールは、単に外側についてなにも知らない。
## コンポーネントについて
## ディレクトリを分割、管理する方法
## 最後に
## 参考文献
- [世界一わかりやすいClean Architecture](https://www.slideshare.net/AtsushiNakamura4/clean-architecture-release)
- [Clean ArchitectureでAPI Serverを構築してみる](https://qiita.com/hirotakan/items/698c1f5773a3cca6193e)
- [実践クリーンアーキテクチャ](https://qiita.com/nrslib/items/a5f902c4defc83bd46b8)
= [API サーバーを Clean Architecture で構築する](https://tech-blog.optim.co.jp/entry/2019/01/29/173000)