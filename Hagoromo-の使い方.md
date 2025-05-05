<img src="https://github.com/user-attachments/assets/bf6220db-3554-4181-a604-5d46eda004f1" width="80%" />

<br/>
<br/>

　**Hagoromo** は **Anim Node** として実装しています。

　ここでは主にノードの設定と物理の調整方法について説明します。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 物理シミュレーション実行に必ず必要なデータ :

<br/>

　以下の 2 つが **Hagoromo** における物理シミュレーションで必須となります。

<br/>

　　　**( 1 ) スケルトン**

　　　　　└ シミュレーション対象にするチェーンには、ボーンが 2 つ以上含まれている必要があります。

<br/>

　　　**( 2 ) スキンウェイトが設定されたスケルタルメッシュ**

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 基本設定 :

<br/>

　**▼ Hagoromo ノードを配置する**

<br/>

　　　**( 1 ) Anim BP を開きます**

<br/>
<br/>

　　　**( 2 ) Anim Graph Node Editor にて適当な位置で右クリックします**

<br/>
<br/>

　　　**( 3 ) 検索ボックスに **hagoromo** と入力します**

<br/>

　　　　　![ss_02](https://github.com/user-attachments/assets/3c1d8b2e-81e3-4fef-bf8b-579bc0d66f94)

<br/>
<br/>

　　　**( 4 ) 検索結果として出力される **Hagoromo** を選択します**

<br/>

　　　　　![ss_00](https://github.com/user-attachments/assets/b2106609-d974-47e7-b8b2-410ff9f4109d)

<br/>
<br/>

　　　**( 5 ) エディタ上に **Hagoromo** ノードが配置されていることを確認します**

<br/>

　　　　**※当該 Wiki ではこれを単に ノード と呼称していることがあります。**

　　　　　![ss_00](https://github.com/user-attachments/assets/78b5b104-3e87-4466-89da-676c6d59583a)

<br/>

<br/>
<br/>
<br/>
<br/>

　**▼ 物理シミュレーションを適用したいチェーンを設定する**

<br/>

　　　**( 1 ) Hagoromo ノードを選択します**

<br/>
<br/>

　　　**( 2 ) Detailsパネル >> Hagoromo Chain Settings の + ボタンを押下します**

<br/>

　　　　　![ss_01](https://github.com/user-attachments/assets/fb3893ed-d6fc-432a-8570-7fcf6d423c1f)

<br/>
<br/>

　　　**( 3 ) RootBone にシミュレーション対象にしたいチェーンの根元のボーンを指定します**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/9b0a6b2d-b573-4203-82e2-c31e044ee2d0" width="50%" />

<br/>
<br/>

　　　　　　　ルートボーンは複数指定することもできます。

　　　　　　　例えば複数のチェーンで構成される髪やクロスをシミュレーションしたい場合に利用します。

<br/>
<br/>

　　　**( 4 ) コンパイルします**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/1c866649-16fd-4f30-94e4-6b720dc7a821" width="50%" />

<br/>
<br/>
<br/>
<br/>

　基本設定は以上です。

　この時点でスケルタルメッシュやアクターを動かすことで、

　動きは微妙かもしれませんが、物理シミュレーションが行われることは確認できるかと思われます。

<br/>
<br/>

**※以下は髪をシミュレーション対象にした例です。パラメータの調整も行っています。**
　　　![mov_00](https://github.com/user-attachments/assets/9e289aef-730f-4359-86de-7d0d0d526a70)

<br/>
<br/>

　また、現状の設定ではシミュレーション対象にしたボーンがキャラクターなどと重なり、

　髪やクロスが貫通して見えるかと思います。

　物理の調整方法や貫通を防止する方法については以降の項目で解説します。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 当たり判定の設定 :

<br/>

　**▼ ボディコライダを設定して揺れ物の貫通を防止する**

<br/>

　　　**( 1 ) 物理アセットを作成します**　　　

<br/>
<br/>
<br/>

　　　　　<img src="https://github.com/user-attachments/assets/affb4aa0-fefc-402d-9a03-ecb114a5433d" width="60%" />

<br/>
<br/>

　　　　　　**Hagoromo** でボディコライダの設定は **Unreal Engine** の **物理アセット** で行います。

　　　　　　注意点として現時点では **スフィア、カプセル** の 2 種類のみサポートしています。

　　　　　　物理アセットの作り方が分からない場合は **[物理アセットの作成方法](https://github.com/nozoxa/Hagoromo/wiki/%E7%89%A9%E7%90%86%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95)** を参考にしていただけますと幸いです。

<br/>
<br/>

　　　**( 2 ) Hagoromo ノード > Hagoromo Body Collider Settings に物理アセットをセットします**　

<br/>
<br/>
<br/>

　　　　　<img src="https://github.com/user-attachments/assets/39793861-7ef1-404b-aa8a-2185ccb6cb3d" width="60%" />

<br/>
<br/>
<br/>
<br/>

　　　**( 3 ) コンパイルします**

<br/>
<br/>
<br/>
<br/>

　　　**( 4 ) Hagoromo Debug Visualizer を開きます**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/0eb57a12-55bd-4f6e-aefa-7cbb9da4fedd" width="85%" />

<br/>
<br/>
<br/>
<br/>

　　　**( 5 ) ShowBodyCollider ボタンを押下します**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/472caba8-8ca0-4c69-a10b-0786228f393a" width="95%" />

<br/>
<br/>
<br/>
<br/>

　　　**( 6 ) 物理アセットのコライダがデバッグ描画されることを確認します**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/0c888a72-c4f1-429b-8331-fae2f35f695b" width="60%" />

<br/>
<br/>

　　　　　　　デバッグ描画が正常に行われている場合は物理アセットの設定がうまくいっています。

<br/>
<br/>
<br/>
<br/>

　**▼ チェーンのコライダのサイズを調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/cff4cb11-5168-435d-a018-77d1aaa6acea" width="50%" />

<br/>
<br/>

　　　　シミュレーション対象のボーンには上記画像のようなスフィアの当たり判定が **自動で** 割り当てられます。

<br/>
<br/>

　　　　　　　<img src="https://github.com/user-attachments/assets/5e66bf1a-8d02-42c1-b0d5-1d705d7d4dff" width="100%" />

<br/>
<br/>

　　　　これは **Hagoromo ノード > Hagoromo Debgu Visualizer > Show Bone Colliders ボタン**  を押下することで

　　　　確認できます。

　　　　この判定が **ボディコライダ** と衝突し、外側に押し出されることで揺れ物の貫通が防止されています。

<br/>
<br/>

　　　　　<img src="https://github.com/user-attachments/assets/029d738e-2637-440a-9ca5-c6917183f54f" width="45%" />

<br/>
<br/>

　　　　スフィアの半径は **BoneSphereColliderRadius > Radius** にて変更可能です。

<br/>
<br/>

　　　　調整の注意点としてスフィアのサイズが小さすぎる場合、押し出し量も少なくなるため、

　　　　ボーンがボディに密着するようになり、髪や布の一部が貫通して見えやすくなってしまうかもしれません。

<br/>
<br/>

　　　　　　　**※このようなケースではスフィアの半径を大きくすると貫通が改善されます**

　　　　　　　<img src="https://github.com/user-attachments/assets/bf29c287-fab0-47d4-9c3f-9923e8d9d964" width="50%" />

<br/>
<br/>
<br/>
<br/>

　　　　またはボーンとボーンの間に大きな隙間ができ、そこに衝突判定がないため貫通が目立ってしまうかもしれません。

<br/>
<br/>

　　　　　　　**※このようなケースでもスフィアの半径を大きくして隙間を減らすことで、貫通を改善できます。**

　　　　　　　　**または処理負荷が増加してしまいますが、エッジの判定を有効にすることでも問題に対応できます。**

　　　　　　　<img src="https://github.com/user-attachments/assets/f9b0d838-bc41-4bd2-9471-63b2dc3b947a" width="50%" />

<br/>
<br/>

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 物理挙動の調整 :

<br/>

　**▼ 剛性を調整する**

<br/>

　　　剛性は揺れ物の固さを表します。

　　　**Hagoromo** では以下を参考に設定を行います。

<br/>

**※1**

| 材質  | 剛性 |
| ------------- | ------------- |
| コンクリート | 1.0 |
| 木材  | 0.24 |
| レザー  | 0.004 |
| 腱  | 0.002 |
| ゴム  | 0.00004 |
| 筋  | 0.0000002 |
| 脂肪  | 0.00000004 |

<br/>
<br/>

　　　これはあくまでも目安になります。

　　　最終的には見た目に納得できるものを設定してください。

　　　デフォルトでは **0.004( レザー )** が設定されています。

<br/>
<br/>

　**※1**

　　　値については **XPBD** の考案者の一人である **Miles Macklin** 氏の記事を参考にしています。

　　　https://blog.mmacklin.com/2016/10/12/xpbd-slides-and-stiffness/

　　　**Hagoromo** では扱いやすいように **0.0 ～ 1.0** にマッピングしています。

<br/>
<br/>
<br/>
<br/>

　**▼ 摩擦を調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/145f200b-02b9-47d0-89a6-535d646bd2ea" width="50%" />

<br/>
<br/>

　　　ノードの **Friction** から **0.0 ～ 1.0** の間でコントロールできます。

　　　摩擦はボディコライダとボーンのスフィアコライダが衝突した場合に働きます。

　　　摩擦が大きいほどザラザラとした表面に抵抗のあるような質感を表現できます。

　　　反対に小さい場合はツルツル、スベスベとした印象を与えるでしょう。

<br/>
<br/>
<br/>
<br/>

　**▼ "アクター" の "移動" によって発生する力を調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/0ffc6282-bfbc-4833-97c0-0964cdce72eb" width="50%" />

<br/>
<br/>

　　　　　**World Velocity Damping > Damping** に **0.0 ～ 1.0** の間で調整します。

　　　　　値が大きいほど力が減衰するため、暴れの起きにくい落ち着いた( 固い )物理挙動になります。

<br/>
<br/>
<br/>
<br/>

　**▼ "アクター" の "回転" によって発生する力を調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/f000e4c0-9817-465a-9250-6896fc806456" width="50%" />

<br/>
<br/>

　　　　　**World Angular Velocity Damping > Damping** に **0.0 ～ 1.0** の間で調整します。

<br/>
<br/>
<br/>
<br/>

　**▼ ボーンの "移動"、 "回転" によって発生する力を調整する**

<br/>

　　　ルートボーンや腰骨のアニメーションによって発生する大きな力で、揺れ物が破綻する場合があります。

　　　ここではそのような力をコントロールする手順を説明します。

<br/>

　　　　**( 1 ) Simulation Root Bone に力を調整したいボーンを指定します**

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/6d8248a5-b45f-4259-8daf-dad5cfad8e1a" width="50%" />

<br/>
<br/>

　　　　**( 2 ) Simulation Velocity Damping > Damping で "移動" によって発生する力を調整します**

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/ac3a3aa9-1570-484e-b623-f35db885ee91" width="50%" />

<br/>
<br/>


　　　　　　**Damping** を **1.0** にすると **Simulation Root Bone** の姿勢がいくら変化しても、

　　　　　　物理シミュレーションの結果に影響を及ぼさないようになります。

<br/>
<br/>

　　　　**( 3 ) Simulation Angular Velocity Damping > Damping で "回転" によって発生する力を調整します**

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/b90d6f29-8a27-4b35-a50d-5ef67d0dbcc8" width="50%" />

<br/>
<br/>

　　　　　**[ プログラマ向けの補足 ]**

<br/>

　　　　　　　技術的にはシミュレーション実行前に姿勢の変化をシミュレーション対象のボーンの今の座標と、

　　　　　　　前フレームの座標に反映しておき、位置ベースの物理計算によって

　　　　　　　力が発生しないようにしています。 ( 参考. SolverInternal::ApplySimulationRootBone() )

　　　　　　　**Simulation Root Bone** の逆行列で基底を変換して力を相殺することも検討しましたが、

　　　　　　　変換負荷が高いことと、アニメーションポーズに関連したコンストレイントと相性が悪かったため、

　　　　　　　採用を見送っています。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## クロスシミュレーションのやり方 :

<br/>
<br/>

　<img src="https://github.com/user-attachments/assets/7f5f590b-0bce-4855-8016-00d1ddc6291e" width="65%" />

<br/>
<br/>

　　**Hagoromo** はデフォルトではシミュレーション対象のチェーンに対して上記画像の

　　縦方向の **Structural** コンストレイント(  制約 )を導入しています。

　　そのためチェーンが千切れたり、重力によって過剰に伸びたりせず、適当な長さが維持されています。

　　しかし、クロスの場合は縦方向の距離制約だけでは布が横に大きく広がってしまいます。

　　ここではクロスシミュレーションに役立つコンストレイントを説明します。

<br/>
<br/>

　　**※ [ 前提条件 ] チェーンを時計回り、もしくは反時計周りに設定する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/d009c5a3-1eca-4c0c-ad36-6cee2bf63d60" width="50%" />

<br/>
<br/>

　　　　縦方向以外の制約を計算するにあたり、チェーンのデータが隣接していると計算が簡単になります。

　　　　現時点ではノードの設定時点で、チェーンが時計・反時計回りに登録されていることを前提にしています。

<br/>
<br/>
<br/>
<br/>

　　　**▼ シミュレーション対象のボーンに横方向の距離制約を追加する**

<br/>

　　　　<img src="https://github.com/user-attachments/assets/f31af836-79bf-4dfc-b616-31e61970e8c3" width="50%" />

<br/>
<br/>

　　　　　これは横方向の **Structural** に該当します。

　　　　　**Use Horizontal Structural Constraint** にチェックを入れることで制約が有効になります。

<br/>
<br/>

　　　　　**[ ループ構造の対応 ]**

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/889dc594-2260-4863-ae72-e0201515d44d" width="50%" />

<br/>
<br/>
　　　　　　　シミュレーション対象がスカートのように横方向にループした構造の場合は、

　　　　　　　追加で **Loop Horizontal Structure** にもチェックを入れてください。

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/593e85c0-bf64-40c1-b875-4a91a9453ea5" width="70%" />

<br/>
<br/>

　　　　　　　これにより、最初のチェーンと最後のチェーンにも横方向の距離拘束が追加されます。

<br/>
<br/>
<br/>
<br/>

　　　**▼ シミュレーション対象のボーンに対角線の距離制約を追加する**

<br/>

　　　　<img src="https://github.com/user-attachments/assets/e34cf3ab-88e1-4b88-88d1-2334a79ecac8" width="60%" />

<br/>
<br/>

　　　　　これは **Shear** に該当します。

　　　　　**Use Shear Constraint** にチェックを入れることで拘束が有効になります。

　　　　　**Shear** はクロスの "歪み" の補正を行います。

<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/cf14d5fc-e6b2-482c-bb37-046c007dd54b" width="60%" />

<br/>
<br/>

　　　　　補正の強弱は **Shear Stiffness** で調節できます。

<br/>
<br/>
<br/>
<br/>

　　　**▼ シミュレーション対象のボーンに曲げ制約を追加する**

<br/>

　　　　<img src="https://github.com/user-attachments/assets/1c02fb2e-1718-4576-af16-bccd26ff0433" width="60%" />

<br/>
<br/>

　　　　　これは **Bend** に該当します。

　　　　　**Structural** 同様に垂直・水平方向で個別に設定できますが、ほぼ同じであるため、まとめて説明します。

　　　　　**Use Vertical/Horizontal Bend Constraint** にチェックを入れることで拘束が有効になります。

　　　　　**Bend** はクロスの "曲がり具合" を補正します。

<br/>

　　　　　　**※クロスを横から見た図です。間隔を空けて距離拘束を行うことで自然な垂れ具合を表現できます。**

　　　　　　<img src="https://github.com/user-attachments/assets/0b5cbe6a-2909-49fe-bda0-695c6cf52671" width="70%" />

<br/>
<br/>

　　　　　補正の強弱は **Vertical/Horizontal Bend Stiffness** で調節できます。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## アニメーションポーズを尊重した物理シミュレーションのやり方 :

<br/>

　本質的にはシミュレーション結果をアニメーションポーズに近づけるだけです。

　**Hagoromo** は位置ベースの物理シミュレーションを採用しているため、

　シミュレーション中のボーンの座標をオリジナルのボーンの座標に寄せるだけでもそれっぽくなります。

　**Hagoromo** ではもう一歩作り込めるように位置以外の制約も実装しました。


<br/>
<br/>

　　**▼ [前提条件] Use Anim Pose Constraint にチェックを入れる**

<br/>

　　　<img src="https://github.com/user-attachments/assets/69d618ed-6696-4798-a9a4-4aa110aa771d" width="60%" />

<br/>
<br/>

　　　以降で紹介するコンストレイントは表題のフラグにチェックを入れることで有効になり、

　　　併せてエディタ上にてパラメータが出現するようにしています。

<br/>
<br/>
<br/>
<br/>

　　**▼ アニメーションポーズからの距離制約**

<br/>

　　　<img src="https://github.com/user-attachments/assets/afd154b6-c0dc-42bf-b2ed-fcf899075f4e" width="50%" />

<br/>
<br/>

　　　　　**Use Anim Pose Constraint Movalbe Radius** にチェックを入れることで当該拘束が利用可能になります。

<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/da022512-248d-4a4a-955c-598cd29d0027" width="50%" />

<br/>
<br/>

　　　　　この拘束はアニメーションポーズ( ボーン )からの離れられる距離を設定します。

<br/>
<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/77f7aa33-b5a7-4b0f-85fe-2ef9fbf53fbd" width="30%" />

<br/>
<br/>

　　　　　距離は **Anim Pose Constraint Movable Radius > Radius** で指定します。

<br/>
<br/>

　　　　　　<img src="https://github.com/user-attachments/assets/8605dab1-7eb2-4b1c-a9f3-b9441a981b4a" width="65%" />

<br/>
<br/>

　　　　　画像の赤色のボーンはシミュレーション中のポーズ( ボーン )を表しています。

　　　　　シミュレーション中のボーンが **Radius** よりも離れたとき、拘束が起動して

　　　　　**Radius** で定義された可動域に位置を戻します。

　　　　　**Radius** がほとんど **0** に近い場合、シミュレーション結果はほぼアニメーションポーズに一致します。

　　　　　また、拘束によって位置を戻す速度は **Damping** を通じて調整することができます。

　　　　　**Damping** を大きくすることで遅延してアニメーションポーズに近づくようになります。

　　　　　動きに緩急を付けたい場合は **Damping** を **0** より大きくすると良いでしょう。

<br/>
<br/>
<br/>
<br/>

　　**▼ アニメーションポーズからの角度制約**

<br/>

　　　<img src="https://github.com/user-attachments/assets/bb548210-f1f5-4830-900b-02a05705e30c" width="50%" />

<br/>
<br/>

　　　　　**Use Anim Pose Constraint Limit Angle** を **ON** にすると当該拘束が有効になります。

　　　　　**Anim Pose Constraint Movalbe Radius** の **角度版** です。

　　　　　アニメーションポーズ( ボーン )を基準にどれだけ曲げられるかを制約します。
<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/7f4eaa11-38d5-4e32-868e-d94f9f0eb244" width="50%" />

<br/>
<br/>

　　　　　角度は **Angle** に度数法で指定します。

　　　　　拘束力の減衰は **Damping** で調整します。

　　　　　**Damping**  が大きいほど、遅延しながらはみ出した角度が元に戻されます。

<br/>
<br/>
<br/>
<br/>

　　**▼ アニメーションポーズからの平面制約**

<br/>

　　　<img src="https://github.com/user-attachments/assets/94fd4132-fe0d-46dd-8a4c-0f411bcf558d" width="50%" />

<br/>
<br/>

　　　　　当該機能は **Use Anim Pose Constraint Planar** にチェックを入れることで有効になります。

<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/39007115-50c9-435d-9f5b-59d05ab4ca8f" width="60%" />

<br/>
<br/>

　　　　　平面の法線はチェーン単位で **Hagoromo Chain Settings > Anim Pose Constraint Planar Axis** から指定します。

<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/fd48b580-0822-4971-b6dc-1f546bd1887f" width="70%" />

<br/>
<br/>

　　　　　当該コンストレイントはボーンの任意の軸を法線とした平面上にシミュレーション結果を拘束します。

　　　　　画像のように頭が傾くと髪がおでこの奥にめり込んでしまうことがあります。

　　　　　平面コンストレイントを有効にし、シミュレーションした位置を平面上に固定することで、

　　　　　この問題を改善できます。

　　　　　単体で改善が難しい場合は、これまでに紹介したコンストレイントと組み合わせると効果的かもしれません。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## その他・コンストレイント :

<br/>

　　**▼ 親ボーンからの相対角度拘束**

<br/>

　　　<img src="https://github.com/user-attachments/assets/fbf20cdd-54ec-48b3-a075-e6d642efdb16" width="75%" />

<br/>
<br/>

　　　　　これはデモにおいて **帯** のシミュレーションに使用しました。

　　　　　ノードにて **Use Relative Limit Angle Constraint** のフラグを **ON** にすることで機能が有効になります。

<br/>
<br/>

　**コンストレイント** はグラフィックスプログラミングで言うところの **シェーダ** のようなものだと思っています。

　正解はなく、アイディア次第では他の作品と大きく差別化できる要素となる可能性を秘めています。

　面白い拘束のアイディアが思い浮かんだら、ぜひ実装して遊んでみてください！

<br/>
<br/>
<br/>
<br/>

---

<br/>

## ボーン単位でパラメータを調整する方法 :

<br/>

　<img src="https://github.com/user-attachments/assets/7bdae815-0a7c-42f4-87de-e46adc728bf9" width="60%" />

<br/>
<br/>

　　ボーン単位の調整は **カーブ** で行います。

　　基本的に各パラメータには **Multiplier Cuver** という名前のカーブを用意しています。

　　**縦軸** はパラメータに **乗算** する値です。 

　　**横軸** は正規化されたボーンの長さ( または番号 )になっており、 **0.0 ～ 1.0** の範囲で指定します。

<br/>

　　　<img src="https://github.com/user-attachments/assets/df87ab97-8995-4504-9312-f245346ecdcb" width="75%" />

<br/>
<br/>

　　正規化されたボーンの長さは上記ステップで計算されます。

　　正規化された値を **横軸** に設定することでボーン単位でのパラメータ調整が可能になっています。

<br/>
<br/>
<br/>
<br/>

　　**▼ ノードに含まれるボーン全体をカーブで調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/67876914-8331-47c4-a1ae-c1375f55a127" width="60%" />

<br/>
<br/>

　　　　　これはおおまかな調整に向いており、ノードの **Hagoromo General Settings** に含まれている

　　　　　カーブで行います。

　　　　　ここでのパラメータ変更は **Hagoromo Chain Settings** に登録されている **すべてのボーン** に影響があります。

<br/>
<br/>
<br/>
<br/>

　　**▼ チェーンに含まれるボーン単位で細かく調整する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/d574fb3b-4d5c-4a4c-9cc3-05a60d663f70" width="60%" />

<br/>
<br/>

　　　　　こちらは **Hagoromo Chain Settings** のカーブで行います。

<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/4eadba38-8304-4eb7-aeb4-d4b2025e881e" width="60%" />

<br/>
<br/>

　　　　　**Override XXX** にチェックを入れるとチェーン単位のパラメータ設定が有効になり、

　　　　　**Hagoromo General Settings** のパラメータを上書きします。

<br/>
<br/>
<br/>
<br/>

　調整のフローは様々あるかと思われますが、まずは **Hagoromo General Settings** でざっくり調整し、

　挙動がいまひとつなチェーンを **Hagoromo Chain Settings > Override XXX** で詰めていくのが良いかと思われます。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## アニメーションカーブで物理のブレンド率を調整する方法 :

<br/>

　　**▼ AnimBP内の全てのノードのブレンド率を調整する**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/0c870a36-7e22-4d27-8d35-5c3e28ed2b46" width="70%" />

<br/>
<br/>

　　　　　　**Hagoromo_Alpha** カーブを追加してブレンドを調整するだけです。

<br/>
<br/>
<br/>
<br/>

　　**▼ AnimBP内の特定のノードのブレンドを調整する**

<br/>

　　　　　こちらの手法では "髪だけ物理を切りたい"、のようなことがアニメーションカーブから設定できます。

<br/>
<br/>

　　　　　　**( 1 ) ノードの Hagoromo Animation Curve Number にカーブ識別番号を設定します**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/71e1bb67-b670-47c5-bb75-86b77ea27fbe" width="70%" />

<br/>
<br/>
<br/>
<br/>

　　　　　　**( 2 ) Hagoromo_Alpha_識別番号 のカーブでブレンド率を調整します**

<br/>

　　　　　<img src="https://github.com/user-attachments/assets/2f623435-ffbd-4217-adb4-5b3e4882fb4a" width="70%" />

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 振動の改善策 :

<br/>

　**▼ 許容深度を増やして押し出しによって発生する力を抑える**

<br/>

　　　<img src="https://github.com/user-attachments/assets/6882818f-269b-49ce-9c6e-e6a4d91edd46" width="50%" />

<br/>
<br/>

　　　　　許容深度は **Collider Penetration Depth** で指定します。

<br/>
<br/>

　　　**※青が押し出し後のコライダです。**

　　　<img src="https://github.com/user-attachments/assets/6614fa26-2559-4771-9f9c-f092227a88c6" width="75%" />

<br/>
<br/>

　　　　　若干のコライダのめり込みを許容することで、押し出し時に発生する力が弱まるかつ、

　　　　　しばらくの間めり込みが維持されるためコライダの **侵入 → 分離 → 侵入 → 分離 ......** による振動が改善されます。

<br/>
<br/>
<br/>
<br/>

　**▼ 押し出し処理をフレーム分散させる**

<br/>

　　　<img src="https://github.com/user-attachments/assets/9a0588b7-36fa-40c1-bd1c-97d02ef65cea" width="50%" />

<br/>
<br/>

　　　　　押し出し結果をどれだけ反映させるかを **Collision Blend** にて、 **0.0 ～ 1.0** の間で指定します。

　　　　　**0.0 < Collision Blend < 1.0** のとき押し出しが遅延し、滑らかな押し出しになり、振動の軽減が期待されます。

　　　　　注意点として、0.0 に近い値にしてしまうと貫通が目立ちやすくなります。

　　　　　0.98 のようにほぼ 1.0 に近いような値でも十分効果はあるため、様子を見ながら調整してください。

<br/>
<br/>
<br/>
<br/>

　**▼ 摩擦を大きくする**

<br/>


　　　摩擦はコライダの衝突時に発生します。

　　　摩擦を大きくすることで押し出し時に発生する力が減衰するため、振動の改善が期待されます。

<br/>
<br/>
<br/>
<br/>

　**▼ [ プログラマ向け ] フレームレートを安定させる**

<br/>

　　　　コマンド **t.MaxFPS 30** などで振動が改善する場合、

　　　　フレームレートが不安定になっていることが原因の可能性が高いです。

　　　　この問題は以下のような対策で改善できる可能性があります。

<br/>

　　　　　　**● 固定フレームレートにする**

　　　　　　**● 負荷軽減を実施してフレームレートを安定させる**

　　　　　　**● プラグインを改造して平均化された Delta Time を導入する**

　　　　　　**● プラグインを改造してサブステップ実行を実装して物理挙動を安定させる**

<br/>
<br/>

　　　　理想的には物理の計算を専用のスレッドにて一定のタイムステップで実行したいところですが、

　　　　**Unreal Engine** でこれを実現するにはもしかしたらエンジンの修正が必要になり、

　　　　実装・保守のコストが非常に高くなる恐れがあります。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## 貫通の改善策 :

<br/>

　**▼ ボーンのスフィアコライダ、物理アセットのコライダを調整する**

<br/>

　　　**当たり判定の設定** で触れたようにコライダのサイズが小さすぎる場合は

　　　貫通が目立つ場合があります。

<br/>
<br/>
<br/>
<br/>

　**▼ 平面コライダを活用する**

<br/>

　　　<img src="https://github.com/user-attachments/assets/c9c6c88c-375f-401c-9572-0d64aba6c062" width="70%" />

<br/>
<br/>

　　　　　設定は **Hagoromo Additional Collider Settings** から行えます。

<br/>

　　　　　　**( 1 )**

　　　　　　　　平面の原点となるボーンを指定できます。

　　　　　　　　指定がない場合は **スケルトンメッシュのピボット** が原点になります。

<br/>
<br/>

　　　　　　**( 2 )**

　　　　　　　　原点のオフセットです。

<br/>
<br/>

　　　　　　**( 3 )**

　　　　　　　　角度のオフセットです。

<br/>
<br/>

　　　<img src="https://github.com/user-attachments/assets/31323a48-f33d-4f4d-b8e2-0bcd5df646fe" width="55%" />

<br/>
<br/>

　　　　　例えば平面コライダで髪が身体の前に貫通しないようにすることができます。

　　　　　黒色の矢印が押し出し方向を表しています。

　　　　　デバッグ描画は **Show Plane Colliders** ボタンを押下することで表示されます。

<br/>
<br/>
<br/>
<br/>

　**▼ エッジコライダを有効にする**

<br/>

　　　<img src="https://github.com/user-attachments/assets/fb8a12da-f9f0-40f6-839d-f1e5714d2cf7" width="50%" />

<br/>
<br/>

　　　　　処理負荷は上がってしまいますが **Use Edige Collider** にチェックを入れることで、

　　　　　ボーンとボーンの間に線分のコライダが生成されるようになります。

　　　　　このコライダによってより貫通が防止されます。

<br/>
<br/>
<br/>
<br/>

　**▼ 平面コンストレイントを活用する**

<br/>

　　　**アニメーションポーズからの平面制約** で紹介したようにシミュレーション結果を

　　　ボーンの姿勢を基にした平面に拘束することができます。

　　　前髪など特定の平面のみの動きで十分なチェーンは **平面コンストレイント** を利用することで、

　　　貫通を軽減することができます。

<br/>
<br/>
<br/>
<br/>

　**▼ Solver Iterations の数を増やす**

<br/>

　　　<img src="https://github.com/user-attachments/assets/1e5e2dbb-c79f-4e13-ba67-043dae45cffd" width="70%" />

<br/>
<br/>

　　　　　　数値を上げることで衝突解決処理の回数が上昇します。

　　　　　　その分だけ処理負荷も増加してしまいますが、貫通は改善されるはずです。

　　　　　　また、衝突判定とは関係がありませんが反復回数を上げることで **剛性** の品質も向上します。

<br/>
<br/>
<br/>
<br/>

　**▼ ボーンとメッシュの隙間を広げる**

<br/>

　　　<img src="https://github.com/user-attachments/assets/9bcdd23e-78ee-4cda-824c-da68a9ddb9b7" width="70%" />

<br/>
<br/>

　　　　　これはモデルやアニメーションデータの修正が必要になります。

　　　　　画像のようにボディとシミュレーション対象のチェーンの間の隙間を広げることで、

　　　　　ボーンのスフィアコライダを違和感なく、大きめのサイズで配置することができるようになります。

　　　　　大きくなったスフィアコライダによって貫通が一層防止されます。

<br/>
<br/>
<br/>
<br/>

　**▼ 補助骨で貫通を防止する**

<br/>

　　　**[CEDEC2024 UnityのHumanoidと共存するキャラクタジョイント制御と制作ワークフロー](https://technote.qualiarts.jp/article/82/)**

　　　上記、 **QualiArts** さんの技術ブログの **[揺れ骨のサポート補助骨](https://technote.qualiarts.jp/article/82/#%E6%8F%BA%E3%82%8C%E9%AA%A8%E3%81%AE%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E8%A3%9C%E5%8A%A9%E9%AA%A8)** が参考になります。

　　　**Hagoromo** の計算を実行する前に揺れものが貫通しにくいアニメーションポーズを

　　　ガイドラインとして出力しておき、味付け程度に **Hagoromo** で物理挙動を乗っけることで

　　　破綻の少ない安定したシミュレーション結果を生成できるはずです。

　　　**Unreal Engine** の場合は **コントロールリグ** で実装すると良いかもしれません。

　　　またはランタイムで処理せずにアニメーションデータとしてベイクすることもできますが、

　　　この場合はデータサイズが増加する懸念があります。

<br/>
<br/>
<br/>
<br/>

---

<br/>

## デバッグ描画機能 :

<br/>

| ボタン  | コマンド | 説明 |
| ------------- | ------------- | ------------- |
| ShowBoneCollider | p.Hagoromo.ShowBoneColliders | 物理アセットで指定されたボディコライダを表示します |
| ShowBodyCollider  | p.Hagoromo.ShowBodyCollider | シミュレーション対象のスフィアコライダを表示します |
| ShowPlaneColliders  | p.Hagoromo.ShowPlaneColliders | 平面コライダを表示します |
| ShowStructures  | p.Hagoromo.ShowStructures | 上下左右の距離拘束を表示します |
| ShowShearStructures  | p.Hagoromo.ShowShearStructures | 対角線の距離拘束を表示します |
| ShowFixedBledns  | p.Hagoromo.ShowFixedBlends | 固定点の情報を表示します |
| ShowAnimPoseMovableRadiuses  | p.Hagoromo.ShowAnimPoseMovableRadiusConstraint | アニメーションポーズからの可動域を表示します |
| ShowAnimPoseLimitAngles  | p.Hagoromo.ShowAnimPoseLimitAngleConstraint | アニメーションポーズからの制限角度を表示します |
| ShowAnimPosePlanarAxes  | p.Hagoromo.ShowAnimPosePlanarConstraint | アニメーションポーズからの平面拘束を表示します |
| ShowRelativeLimitAngle  | p.Hagoromo.ShowRelativeLimitAngleConstraint | 親ボーンからの相対角度拘束を表示します |
| ShowVelocities  | p.Hagoromo.ShowVelocities | 速度情報を表示します |

<br/>
<br/>
<br/>
<br/>

---

<br/>

## トラブルシューティング :

<br/>

　**▼ Hagoromo ノードが検索結果に出てきません**

<br/>

　　　<img src="https://github.com/user-attachments/assets/fe225579-018c-4869-a230-ba4e4a911aff" width="50%" />

<br/>
<br/>

　　　　　**Hagoromo** プラグインが有効になっているか確認してください。

<br/>
<br/>
<br/>
<br/>

　**▼ 効果が分からないパラメータがあります**

<br/>

　　　<img src="https://github.com/user-attachments/assets/8ecb4113-c349-4a9e-bc74-1c4592797df0" width="70%" />

<br/>
<br/>

　　　　　パラメータをマウスオーバーすることで説明文がポップアップします。

<br/>
<br/>
<br/>
<br/>

　**▼ シミュレーション対象のボーンが見つからずコンパイルエラーが発生します**

<br/>

　　　<img src="https://github.com/user-attachments/assets/be47337e-0cd8-4b4e-87c7-0c76a3325fd1" width="70%" />

<br/>
<br/>

　　　　　**Hagoromo** はボーンの有無を正確に判定するためにプレビューメッシュのスケルトンを参照しています。

　　　　　**Anim BP** のプレビューメッシュが意図通りになっているか確認してください。

<br/>
<br/>
<br/>
<br/>

　**▼ エディタが非アクティブになると物理が暴れます**

<br/>

　　　<img src="https://github.com/user-attachments/assets/b903fa82-5034-46bd-96b4-220710a9727e" width="85%" />

<br/>
<br/>

　　　　この問題は **Use Less CPU When in Background** のチェックを外すことで改善される可能性があります。

　　　　チェックボックスは **エディタ上部のツールバー > Editor Preferences...** にて検索すると見つかります。

　　　　問題の根本的な原因はリアルタイムの可変タイムステップと物理の計算の相性が悪いことにあります。

　　　　問題はアプリケーションに割り当てられる **CPU** リソースが低下することで発生します。

　　　　アプリケーションの更新間隔が伸びることで、タイムステップの間隔も伸びます。

　　　　物理の計算はタイムステップが滑らかで連続になっていることを前提としているため、

　　　　この状況ではカクつきや暴れが起きることがあります。

　　　　**Hagoromo** ではヒッチ対策を **SolverInternal::UpdateDeltaTime()** で行っています。

　　　　ただ今のところは適当な定数で調整しています。

　　　　問題をより改善するためには 何らかの手段でフレームレートを安定させる、速度を平均化する などの

　　　　追加対応が必要かもしれません。

<br/>
<br/>
<br/>
<br/>

---