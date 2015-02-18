==■ サブスクリプション登録==

https://access.redhat.com/home



==■OSP Installerの構築ガイド==

 https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux_OpenStack_Platform/5/pdf/Installer_and_Foreman_Guide/Red_Hat_Enterprise_Linux_OpenStack_Platform-5-Installer_and_Foreman_Guide-ja-JP.pdf

==■OSP Installer構築マシンのOS imageファイルのダウンロード==
RHEL 6.6 Binary DVD

 https://access.redhat.com/downloads/content/69/rhel-6-server-isos__6Server__x86_64/95b4e622-2e40-4826-ac0d-b4e6dab88f08/download-item-page

※ Redhatのアカウント登録が必要です。

==■OSP Installer構築インストールの注意点==

1) ホスト名はすべて小文字にする必要があります。

大文字が混ざると、OSPInstallerの初回実行時にエラーが出ます。(BUG)
(KBによると、数字が混ざった際も同様のバグがある)

2) registerの実行(次の手順の中にも記載)

手順書にはありませんが、インストール後、最初にやるべきは次のコマンドです。

 # subscription-manager register

上記でサブスクリプションのID、pass入力を求められます。

この際、red hatカスタマポータルでサブスクリプションの登録が可能なことも合わせて確認します。

 https://access.redhat.com/management/consumers/

3) hostsの設定

 # vi /etc/hosts

 192.168.0.11 ospinstaller.domain.com ospinstaller    #<-- 追記
 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 ospinstaller.domain.com ospinstaller    #<-- 追記
 ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

確認

 # hostname
 ospinstaller.domain.com

 # hostname -i
 192.168.0.11 127.0.0.1

 # hostname -d
 domain.com

 # hostname -f
 ospinstaller.domain.com

==■OSインストール後の設定==

1. アドレスの設定

 # vi /etc/sysconfig/network-scripts/ifcfg-eth0

例

 DEVICE=eth0
 HWADDR=52:54:00:04:DF:BF
 TYPE=Ethernet
 UUID=723f3c9e-5e2c-4f1d-bd51-cffc23a717bb
 ONBOOT=yes    #<-- 変更
 NM_CONTROLLED=yes
 BOOTPROTO=static    #<-- 変更
 IPADDR=192.168.0.11    #<-- 追記
 NETMASK=255.255.255.0    #<-- 追記
 GATEWAY=192.168.0.1    #<-- 追記
 DNS1=127.0.0.1    #<-- 追記
 DNS2=8.8.8.8    #<-- 追記

2. ネットワークサービスの再起動

 # service network restart

3. サブスクリプションのレジスター

 # subscription-manager register

4. サブスクリプションとリポジトリの有効化

 # subscription-manager list --available

 +-------------------------------------------+
     Available Subscriptions
 +-------------------------------------------+
 Subscription Name: 60 Day Self-Supported Red Hat Enterprise Linux OpenStack Platform Preview
 Provides:          Red Hat Beta
                    Red Hat OpenStack Beta
                    Red Hat Software Collections (for RHEL Server)
                    Oracle Java (for RHEL Server)
                    Red Hat OpenStack
                    Red Hat Enterprise MRG Messaging
                    Red Hat Enterprise Linux Server
                    Red Hat Enterprise Linux High Availability (for RHEL Server)
                    Red Hat Software Collections Beta (for RHEL Server)
                    Red Hat Enterprise Linux Load Balancer (for RHEL Server)
 SKU:               XXXXXX
 Contract:          12345678
 Pool ID:           12344abcdef0123456789abcd123456789     #<-- この値をコピーする
 Available:         Unlimited
 Suggested:         1
 Service Level:     Self-Support
 Service Type:      L1-L3 
 Subscription Type: Standard
 Ends:              xx/xx/xxxx
 System Type:       Virtual


 # subscription-manager attach --pool=12344abcdef0123456789abcd123456789

 # subscription-manager repos --enable=rhel-6-server-rpms

 # subscription-manager repos --enable=rhel-6-server-openstack-foreman-rpms

 # subscription-manager repos --enable=rhel-server-rhscl-6-rpms
 
5. Updateの実行

 # yum update -y

6. OSP-Installerのインストール

 # yum install rhel-osp-installer

==■OSインストール用リポジトリの構築==

RHEL7.0のDVDの内容をhttpでアクセス可能な場所に更改する必要があります。

RHEL 7.0 Binary DVDをダウンロード
※ RedHatページ上のダウンロードリンクより、RHEL 7.0 Binary DVD(rhel-server-7.0-x86_64-dvd.iso)のダウンロードリンクを探します。

Ubuntu Desktop上のApache2でリポジトリを作成する例:

- Disk Image MounterでダウンロードしたRHEL7.0のISOをマウント

※ /media/<User Name>配下にマウントされる

- シンボリックリンクでapache directory配下に接続 (ユーザーが"user"、apacheのディレクトリが"/var/www/html"配下の場合)

 $ mkdir /var/www/html/images
 $ ln -s /media/user/RHEL-7.0¥ Server.x86_64/ /var/www/html/images/

- リンク元の権限変更

 $ chmod 755 /media/user/
 ※ 権限が通らない場合、"chmod 755 /media"を実行

cpコマンドでディレクトリをコピーする場合の注意:

 隠しファイルやディレクトリがコピーされない可能性があるため、十分ご注意ください。 
 全てのファイルがコピーされないと、デプロイが正常に動作しません。

==■ rhel-osp-installer実行時の選択例==

インストールの実行

 #  rhel-osp-installer

-----------
 If you DO NOT want to configure networking please set 'Configure networking on this machine' to No before proceeding. Do this by selecting option 'Do not configure networking' from the list below.
 How would you like to proceed?:

 ネットワークの設定変更を行う場合は、該当項目を選択して変更します。
 主にDHCPのGW、DHCP renge start/endを設定します。
 特にDHCPのGWはデフォルトで自分になっているので、変更が必要です。 
 設定後、「1」(1. Proceed with the above values)を選択して次に進みます。

 Networking setup:
       Network interface: 'eth0'
              IP address: '192.168.0.11'
            Network mask: '255.255.255.0'
         Network address: '192.168.0.0'
            Host Gateway: '192.168.0.1'
        DHCP range start: '192.168.0.12'
          DHCP range end: '192.168.0.49'
            DHCP Gateway: '192.168.0.1'
           DNS forwarder: '8.8.8.8'
                  Domain: 'domain.com'
             Foreman URL: 'https://ospinstaller.domain.com'
           NTP sync host: '0.rhel.pool.ntp.org'
                Timezone: 'Asia/Tokyo'
 Configure networking on this machine: ✓
 Configure firewall on this machine: ✓


-----------
 上記の後でエラーが出る場合、ネットワークや名前解決等に起因している可能性があります。
 接続状況や/etc/resolv.confなどを確認の上、必要に応じて再設定と再実行をしてください。

-----------
 Now you should configure installation media which will be used for provisioning.
 Note that if you don't configure it properly, host provisioning won't work until you configure installation media manually.
 Enter RHEL repo path:

 「1」(1. Set RHEL repo path (http or https URL): http://)を選択し、先の項目で作成したリポジトリのパスを設定します。
 その後、「2」(2. Proceed with configuration)を選択して先に進みます。
-----------
 Enter your subscription manager credentials:

 Red HatサブスクリプションのIDとパスワードを指定し、その後「9」(9. Proceed with configuration)を選択します。
 その後、以下のようなメッセージが出力されますので、忘れずコピーをお願いします。(Foreman UIの初期パスワードを含みます。)

 Starting to seed provisioning data
 Use 'base_RedHat_7' hostgroup for provisioning
 Success!
 * Foreman is running at https://ospinstaller.domain.com
 Initial credentials are admin / 8u562KNM8x5GiF4s
 * Foreman Proxy is running at https://ospinstaller.domain.com:8443
 * Puppetmaster is running at port 8140
 The full log is at /var/log/rhel-osp-installer/rhel-osp-installer.log

==■ Foreman UI(OSP Installer UI)へのアクセス==

上記のURLとID、パスワードでUIへアクセスします。
名前解決ができない場合は、アクセス元端末のhostsファイルに追記するか、IPアドレスでアクセスしてください。


==■デプロイ開始の前に (initrd.img、vmlinuzファイルの更新)==

RedHatのバグのため、初期でコピーされる次の2ファイルが0バイトになってしまいます。

 vmlinuz RedHat-7.0-x86_64-vmlinuz
 initrd.img RedHat-7.0-x86_64-initrd.img

このため、リポジトリから正しいファイルをコピーしなおし、renameします。

例:

 $ cd /var/lib/tftpboot/boot/
 $ wget http://192.168.0.100/images/RHEL-7.0%20Server.x86_64/images/pxeboot/initrd.img
 $ wget http://192.168.0.100/images/RHEL-7.0%20Server.x86_64/images/pxeboot/vmlinuz
 $ mv vmlinuz RedHat-7.0-x86_64-vmlinuz
 $ mv initrd.img RedHat-7.0-x86_64-initrd.img

なお、この操作は ForemanでNew Deploymentを実行し、各ロールにノードを追加した後、デプロイボタンを開始する前に行います。

また、各ファイルはchownとchgrpでrootからforemanユーザーに変更します。

 # chown foreman-proxy RedHat-7.0-x86_64-vmlinuz
 # chgrp foreman-proxy RedHat-7.0-x86_64-vmlinuz

==■ New OpenStack Deployment作成時のパラメータについて==

別紙

==■ デプロイ中の注意点==

Foremanホスト上でControllerインストール中にErrorが出ます。

初回のエラーはDBが未インストールのために出ます。
順次インストール更新されるため、そのまま放置してください。

 err 	Puppet 	Could not prefetch database_grant provider 'mysql': Command mysql is missing
 err 	Puppet 	Could not prefetch keystone_endpoint provider 'keystone': File: /etc/keystone/keystone.conf does not contain a section DEFAULT with the admin_token specified. Keystone types will not work if keystone is not correctly configured

なお、インストールの進捗は、/var/log/messagesに出力されるため、必要に応じて以下を実行して確認する。
(OSP Installer上の表示では、リアルタイムの情報が確認できない)

 $ tail -f /var/log/messages |grep puppet-agent

特にControllerノードはインストールも含む多くの処理が走るため、出力の間隔が長くなることがある。
また、すべてのpuppet agentの処理が完了するまでに時間を要する。

 Finished catalog run in XXX seconds

上記のメッセージが出力されると、puppetの処理完了を表す。

30分以上してもpuppetの出力がまったくでない場合、次のコマンドを実行してみる

 $ puppet agent -vtd  (dはdebug。出力が多くなるため、vtだけでも可。)

再起動時にキックされるので、再起動でも可。
