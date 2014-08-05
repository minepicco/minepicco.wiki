### debファイルの取得

`plumgrid-repo_3.4.7-20140726.144200_amd64.deb`

### LifeCycle VMの準備
1. Ubuntu 12.04.2 LVMのインストール<br/>
   追加でインストールするコンポーネントはOpenSSHのみ。
1. hostsファイルの編集<br/>
   `$ sudo vi /etc/hosts`
<pre>
   <LVM_IP>        347-lvm.domain.com   347-lvm
   127.0.1.1           347-lvm
</pre>
1. apacheのインストール<BR/>
   `$ sudo apt-get update`

