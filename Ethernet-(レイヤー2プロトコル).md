## Ethernet
有線LANのデファクトスタンダード。Ethernet一択。

### Ehernetプロトコル詳細
Ethernetネットワークを流れるパケットのことを「Ethernetフレーム」と呼ぶ。TCP/IPでデータをやり取りするほとんどのパケットがEthernetⅡを使用。EthernetⅡは「ブリアンブル」、「宛先/送信先MACアドレス」、「タイプ」、「Ehternetペイロード」、「FCS」という５つのフィールドで構成。宛先/送信先MACアドレスとタイプを合わせて「Ethernetヘッダー」という。

#### ブリアンブル
「これからEthernetフレームを送りますよ」という64ビットの合図のこと。Wiresharkではキャプチャできない。
#### 宛先/送信先MACアドレス
Ethernetネットワークにおける住所。48ビット。
#### タイプ
レイヤー3でどんなプロトコルを使用しているのかを示す16ビットの識別ID。
#### Ethernetペイロード
上位層のデータそのもの。46バイト（足りない場合パディング）から1500バイト（Maximum Transmission Unit, MTU。超過の場合は分割）まで。
#### Frame　Check　Sequence、FCS


