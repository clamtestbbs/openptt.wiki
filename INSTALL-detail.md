# PttBBS 初步架站手冊

以下內容僅參考 `docs/INSTALL` 裡附的說明

若有任何需要補充與修正的地方歡迎直接修改 :)

***

## ０. 安裝作業系統

在正式進行 PttBBS 的設定與安裝之前，首先要安裝合適的作業系統在它底下運行

目前 Linux (如：Debian、Ubuntu) 、FreeBSD 等平台於近期(2018年)測試過可以運行

在這裡的記錄用的 Linux 發行版本, 則會採用目前仍算主流的 **Ubuntu 作業系統**

詳細版本為：Ubuntu 16.04.2 Desktop **32bit** (下載時須注意**先不要下載成 64bit 版本的**)

而關於各作業系統(發行版)的安裝方式在此不贅述,僅建議參考相關論壇或看板搜尋各教學資訊.

## １. 建立 bbs 、 bbsadm 帳號

### 以 root 的權限

在 Linux 裡，不是直接登入 root 帳號，就是在自己主要會用的帳號開啟 terminal

輸入 `sudo su` 再打自己密碼後，即可獲得該權限。

![](http://i.imgur.com/S1RUO9K.png)

**先取得 root 權限**

1. 打 `vipw`, 加入底下兩行
````
    bbs:*:9999:99::0:0:Ptt BBS:/home/bbs:/home/bbs/bin/bbsrf
    bbsadm::9999:99::0:0:Ptt BBS:/home/bbs:/bin/sh
````
2. 執行 `passwd bbsadm` 設 `bbsadm` 的密碼
3. 在 `/etc/group` 中加入一行
```
    bbs:*:99:
```
4. 執行 `mkdir /home/bbs`
5. 執行 `chown bbs:bbs /home/bbs`
6. 執行 `chmod 700 /home/bbs`


***

## ２. 建議安裝套件 (for Linux核心的作業系統)

之後的過程，可能會先建議你安裝一些自己有記到該安裝的套件，會減少一些摸索的時間

因為 Linux 各發行版本或不同的安裝設定就會使原本有的套件不盡相同

造成之後在嘗試在執行一些指令時會因為剛好沒安裝到，使得結果不如預期甚至卡住，

建議先安裝 `git` 指令，可以用 `apt-get`, `pacman` 等指令檢查自己有沒有安裝到：

***

## ３. 取得 PttBBS 原始碼

### 以下用 bbsadm 的身分

您可以透過下列方式下載到 OpenPtt 的原始程式碼: https://github.com/clamtestbbs/openptt

    git clone https://github.com/clamtestbbs/openptt

執行過程大致如圖：

![](http://i.imgur.com/IeMRaRZ.png)

* 原始未經任何修改的源碼請自行至 http://openptt.sourceforge.net 取得

* 您可以在該目錄下直接透過 git pull 更新至 openptt 較新的源碼. 如:

    cd /home/bbs/openptt; git pull; git rebase


* 如果您的 pttbbs.conf並不存在, 可以拷一份預設的來用:

    cp sample/pttbbs.conf pttbbs.conf

## ４. 修改 pttbbs.conf 

依據您的須求, 修改 pttbbs.conf

這時候就可以依自己喜好及相關需要選擇各種編輯器 (像是 `gedit` , `vim` 或其它介面等)

另外因為 OpenPtt 裡面的中文編碼是Big5，因此如果的編輯器顯示起來是亂碼

![](http://i.imgur.com/PphNvLb.png)

就要注意去調整相關字元編碼的設定，才能正確顯示

![](http://i.imgur.com/T4hzjSd.png)

另外也要注意自己是否有權限編輯 (如果沒有，則要提升權限or切換執行的使用者

一切設定就緒，就準備進行面對成敗的關鍵─編譯

## ５. 編譯 PttBBS

11. 執行 `make OSTYPE=FreeBSD BBSHOME=/home/bbs all install`
    (Linux使用者請把 "`FreeBSD`" 改成 "`linux`")

開始編譯(大致如圖)：

![](http://i.imgur.com/s8gRIux.png)

編譯完成(大致如圖)：

![](http://i.imgur.com/VYVwRPv.png)

這裡能夠順利完成的話，基本上幾乎就可以架起來了

如果編譯發生各種問題，可以記下來，藉由搜尋引擎或論壇爬文討論找到可能的解法

在ptt的話，ptt2.cc 的 PttSrc 就有不少文可以爬看看了

那邊有一些在基本編譯設定上相關的問題, 有不少可以參考的建議、解答

## ６. 架新站才要做的相關設定

**要協助將BBS站資料搬家時務必注意。**

以下步驟是給第一次安裝的時候使用的, 如果您的 BBS中已經有資料了, 請務必**不要**執行本部份步驟.


若確定自己是要架新站：

請執行 `cd sample; make install`，並執行 `cd /home/bbs; bin/initbbs`

## ７. 啟動BBS

`假如一切都很順利的話,這樣子大概就安裝完了
接下來是啟動 bbs 的部份

13. 執行 `cd /home/bbs; bin/uhash_loader` (*註1)
14. 用 root 執行 `cd /home/bbs; bin/mbbsd 23` (註2)

其實也可以用其他port設定，需要的權限就可以小一些

`telnet localhost 23` 看看
new 一個帳號叫 SYSOP , 然後 logout 再 login , 這樣子就會擁有站長權限囉~

在 Linux 桌面裡的 terminal 來試因為預設顯示編碼就是 UTF-8

所以剛連進去看到就都是亂碼，可以自行調整 terminal 顯示**編碼**設定

## ８. 取得站長權限與初步維護BBS系統

其他按照以下設定即可：

再 new 一個帳號叫 guest, 這樣子別人就可以用 guest 參觀你的站了
開板,開群組,以及搬動群組的方法請看 PttSrc 板的文摘

***其他部分或此條目未詳盡之處，將再另開條目補充，這裡只敘述快速架設的方法。***
