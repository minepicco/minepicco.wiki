### debファイルの取得

`例: plumgrid-repo_3.4.7-20140726.144200_amd64.deb`

### LifeCycle VM (LVM)の準備
1. Ubuntu 12.04.2 LVMのインストール<br/>
   追加でインストールするコンポーネントはOpenSSHのみ。
1. hostsファイルの編集<br/>
   `$ sudo vi /etc/hosts`<br/>
    以下の内容を記入する
<pre>
＜LVMのIPアドレス＞        347-lvm.domain.com   347-lvm
127.0.1.1           347-lvm
</pre>
1. apacheのインストール<BR/>
<pre>
$ sudo -H bash
$ apt-get update
$ apt-get install apache2
</pre>
1. PLUMgridパッケージのインストール
<pre>
$ dpkg -i plumgrid-repo_3.4.7-20140726.144200_amd64.deb
$ service apache2 restart
</pre>
