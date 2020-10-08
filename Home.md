# 最初に
共通のノウハウ、有用なHP情報など知見蓄積の場所として使ってください。<br>
無料アカウントのため、public設定となっています。<br>
private/機密情報などは載せないでください。

# 1. バージョン管理
## Git
Git for windowsをインストール・・・gitそのもの<br>
https://gitforwindows.org/<br>
TortoiseGitをインストール・・・GUIソフト<br>
https://tortoisegit.org/<br>
インストール後再起動すれば使えます。<br>

### とりあえず始めるための基本コマンド、用語
Git & TortoiseGitを使う基本コマンド<br>
https://qiita.com/yasushi00/items/74ebfa18545a27cf78d2<br>

#### commit & push取り消し①<br>
git revert `ID` <br>
git push<br>
https://gist.github.com/satoshin2071/4b9a66e0a7ec18a6fa21<br>

#### commit & push取り消し②<br>
git reset --hard `ID` <br>
git push origin +`branch name` <br>
https://awesome-linus.com/2019/03/09/git-push-by-mistake/<br>

#### merge時にコンフリクトした際の対処法<br>
https://futureys.tokyo/lets-resolve-conflict-on-git/

### 参考HP
git,githubの用語一覧が有用<br>
https://employment.en-japan.com/engineerhub/entry/2017/01/31/110000<br>

gitの基本を書き下して記載されており理解しやすい<br>
https://backlog.com/ja/git-tutorial/<br>



## Github
ローカルへクローンの仕方<br>
https://docs.github.com/ja/github/creating-cloning-and-archiving-repositories/cloning-a-repository<br>
こちらの「コマンドラインを使用してリポジトリをクローンする」を実施すればローカルにcloneフォルダを作成でき、Unityで開けるようになります！！<br>
※git bashはcloneを作成したいディレクトリで右クリックすると一覧に表示されます。

# 2. AR開発環境
## Unity
Unity Hubをダウンロード<br>
https://unity3d.com/jp/get-unity/download<br>
バージョン：2019.2.21f1<br>

Unity 基礎<br>
https://www.udemy.com/course/unity-chan-tutorial-01/

## VisualStudio
https://visualstudio.microsoft.com/ja/downloads/<br>
バージョン：2019<br>
モジュール使用：Azureの開発、C++によるデスクトップ開発、ユニバーサルWindowsプラットフォーム開発、Unityによるゲーム開発<br>
Microsoft Windows SDK：10.0.18362.1（新しいバージョンだとPhotonが動きません）

## Hololens2
Unity×Hololens2 tutorial<br>
https://docs.microsoft.com/ja-jp/windows/mixed-reality/mr-learning-base-01<br>

Unity -> VisualStudio -> Holonens<br>
Build & deploy 手順<br>
https://docs.microsoft.com/ja-jp/windows/mixed-reality/mr-learning-base-02<br>

## Android

## CloudService

### Photon
機能：オンラインマルチプレイ<br>
https://www.photonengine.com/ja/photon<br>
PUN2推奨バージョン2.17<br>
2.22(2020/09/14時点最新)だとUWPでBuildできなかったため<br>

Unity×Photon（マルチプレイ）<br>
https://doc.photonengine.com/en-us/pun/v2/demos-and-tutorials/pun-basics-tutorial/intro<br>

Photon仕組み参考<br>
https://friends-hirata-soft.com/%e3%82%88%e3%81%8f%e3%82%8f%e3%81%8b%e3%82%8b%e3%80%80photon%e3%81%ae%e4%bb%95%e7%b5%84%e3%81%bf/<br>

RPC参考<br>
https://www.slideshare.net/GMOCloudJP/photon84<br>

### Vuforia
機能：画像認識<br>

developer portal<br>
https://developer.vuforia.com/<br>

ARマーカー上にオブジェクトを表示参考HP<br>
https://nn-hokuson.hatenablog.com/entry/2018/08/28/192028#Vuforia%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B<br>

Unity×Vuforia×Hololens2<br>
https://docs.microsoft.com/ja-jp/windows/mixed-reality/vuforia-development-overview<br>
Sample Project<br>
https://assetstore.unity.com/packages/templates/packs/vuforia-hololens-1-2-sample-101553

### Microsoft Azure Spatial Anchors
機能：空間認識、アンカー作成、空間認識データ蓄積<br>
公式HPチュートリアル<br>
https://docs.microsoft.com/ja-jp/windows/mixed-reality/mr-learning-asa-01



### Nifcloud
機能：ゲームデータ蓄積、ランキング等<br>
公式HP<br>
https://mbaas.nifcloud.com/<br>

公式HP チュートリアル<br>
https://mbaas.nifcloud.com/doc/current/#/Unity<br>

# 3. programing
## C#
C#基本<br>
https://csharp.sevendays-study.com/<br>

Unity×C#イベント関数<br>
https://docs.unity3d.com/ja/2018.4/Manual/ExecutionOrder.html<br>