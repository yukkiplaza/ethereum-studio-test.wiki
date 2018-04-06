【解決済み】①

Ethereum Studioツールの「Run Contracts」（画面の上部のツールバー中央）をタップしてSandBoxをオープンすると、下記のワーニングが表示される。
```
std.sol:32:12: Warning: This looks like an address but has an invalid checksum.
    return 0x084f6a99003dae6d3906664fdbf43dd09930d0e3;
           ^----------------------------------------^
```
→Ethereumのアドレスのチェックサムを導入済みのバージョンでコンパイルされると、EIP-55の規定によりチェックサムを見てアドレスの整合性を確認している。

→Warningとして出ているので、それ以外の不具合がなければSandboxは動作する。

→アドレスにチェックサムを付けたい場合は、下記のサイトに
```
https://etherscan.io/address/{address} 
ex) https://etherscan.io/address/0x0fd60495d705f4fb86e1b36be396757689fbe8b3
```
のようにアドレスを入れてアクセスすると、ページ内に有効なチェックサムが付与されてアドレスが表示される。

【参照サイト】

[EIP-55について]https://consensysmediajapan.com/4443.html

