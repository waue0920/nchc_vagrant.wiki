# setup hadoop cluster by vagrant vm

本文件能幫助你在 windows 環境內快速建置一套 hadoop 虛擬叢集

## 0. prepare 

1. 安裝 virtualbox 
2. 安裝 vagrant    
  * ps : 以上可至官網下載，或到此網址下載  https://sourceforge.net/projects/hadoop-classroom/files/tool/
3. 建立資料夾 c:\vagrant
4. 下載 課程專用 vm (vagrant box ) 到 c:\vagrant
  * package.box https://sourceforge.net/projects/hadoop-classroom/files/vm/
5. 下載 課程vm啟動腳本到 c:\vagrant 
https://raw.githubusercontent.com/waue0920/nchc_vagrant/master/vagrant_manually/Vagrantfile

### 0.1 檢查

開始 -> 輸入 virtualbox 
要有該程式出現，若沒有請 安裝 virtualbox

開始 -> 輸入 cmd -> 命令提示字元 介面出現

>  vagrant

要有指令列表出來，若沒有請安裝 vagrant 

>  cd c:\vagrant 

>  dir

要有 package.box 與 Vagrant 檔案出現,若沒有請下載檔案


## 開始啟動

> vagrant up 


