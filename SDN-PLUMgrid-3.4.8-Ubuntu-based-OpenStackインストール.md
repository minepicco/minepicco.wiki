### debファイルの取得

`例: plumgrid-repo_3.4.8-20140726.144200_amd64.deb`

### Lifecycle VM (LVM)の準備
1. Ubuntu 12.04.2 LVMのインストール<br/>
   追加でインストールするコンポーネントはOpenSSHのみ。
1. hostsファイルの編集<br/>
   `$ sudo vi /etc/hosts`<br/>
    以下の内容を記入する
<pre>
＜LVMのIPアドレス＞        348lvm.domain.com   348lvm
127.0.1.1           localhost
</pre>
1. apacheのインストール<BR/>
<pre>
$ sudo -H bash
$ apt-get update
$ apt-get install apache2
</pre>
1. PLUMgridパッケージのインストール
<pre>
$ dpkg -i plumgrid-repo_3.4.8-20140726.144200_amd64.deb
$ service apache2 restart
</pre>
1. apt-sourcesにPLUMgrid Repositoryを追加
<pre>
echo "deb http://＜LVMのIPアドレス＞/plumgrid plumgrid denali" > /etc/apt/sources.list.d/plumgrid.list
</pre>
1. apt-sourcesにPLUMgrid Repositoryを追加
<pre>
$ vi /etc/apt/apt.conf.d/25unauthenticated
ファイルに挿入する文字列:
APT::Get::AllowUnauthenticated "true";
</pre>
1. apt-get updateの実行
<pre>
$ apt-get update
</pre>
1. 必要パッケージのインストール
<pre>
$ apt-get install puppet git plumgrid-puppet
</pre>
1. ファイルのコピーおよび配置移動
<pre>
$ cp -r /opt/pg/etc/puppet/modules/* /etc/puppet/modules/
$ mv /etc/puppet/modules/plumgrid-lvm/manifests/* /etc/puppet/manifests/
</pre>
1. site.ppの作成
<pre>
$ cd /etc/puppet/manifests/
$ vi site.pp
</pre>

1. 次の例に沿ってsite.ppを作成する (#■■ がついた行を環境に合わせて変更。今回は任意変更項目は省略。)

<pre>
########### PLUMgrid Platform Configuration ###############
#
$director_ip            = '1.1.1.1'  #■■ ダイレクターのIPを入力。クラスタの場合はカンマ区切りで複数入力。
$virtual_ip             = '1.1.1.1'  #■■ ダイレクターの仮想IPを入力。クラスタを作らない場合も設定する。
$license                = 'PLUMgridLicense'  #■■ PLUMgridのライセンスを入力
$mgmt_dev               = 'eth0'
$fabric_eth             = 'eth1'
$gateway_eth            = 'eth2'
$mtu                    = '1580'
$pack_auth              = 'true'
$release                = 'denali'
$kernel_version         = '3.10.25'
$fabric_mode            = 'l2'

########### PLUMgrid Packages Update ##########
# Change it to "latest" if you want to upgrade plumgrid packages, otherwise let it be "installed".
$plumgrid_pkg_update    = "installed"

########### Build Node (Cobbler, Puppet Master, NTP) ######
# Change the following to the fully-qualified domain name of your build node
# It will be used to deploy, configure, and reconfigure your OpenStack nodes
$build_node_fqdn        = "denali-lvm.denali.com"  #■■ LVMのホスト名をFQDNで設定。例： 348lvm.domain.com

########### NTP Configuration ############
# Change this to the location of a time server in your organization accessible to the build server
# The build server will synchronize with this time server, and will in turn function as the time
# server for your OpenStack nodes
$company_ntp_server     = "ntp.ubuntu.com"

########### Build Node Cobbler Variables ############
# Change these 5 parameters to define the IP address and other network settings of your build node
$cobbler_node_ip        = '1.1.1.1'  #■■ LVMのIPアドレスを設定。例： 172.16.1.1
$node_subnet            = '1.1.1.1'  #■■ LVMのサブネットを設定。例: 172.16.0.0
$node_netmask           = '255.255.255.0'  #■■ LVMのサブネットマスクを設定。 例: ２５５．２５５．０．０
$node_gateway           = '1.1.1.1'  #■■ LVMのデフォルトGWを設定。例： 172.16.1.254
$domain_name            = 'domain.com'  #■■ LVMのドメインを設定。
# This setting likely does not need to be changed
# To speed installation of your nodes, it configures your build node to function
# as a caching proxy storing the Ubuntu install files used to deploy the PLUMgrid nodes
$cobbler_proxy          = "http://${cobbler_node_ip}:3142/"

####### Preseed File Configuration #######
# This will build a preseed file called 'pg-preseed' in /etc/cobbler/preseeds/
# The preseed file automates the installation of Ubuntu
#
# The following variables may be changed by the system admin:
# 1) admin_user
# 2) password_crypted
# Default user is: localadmin
# Default MD5 crypted password is "ubuntu": $6$UfgWxrIv$k4KfzAEMqMg.fppmSOTd0usI4j6gfjs0962.JXsoJRWa5wMz8yQk4SfInn4.WZ3L/MCt5u.62tHDGB36EhiKF1
$admin_user             = 'plumgrid'
$password_crypted       = '$6$KQV6kkiG$wfNo/jH4Ncv2IptLXp8xfN6pFvvSxURD8Sz/.Poc7HiJ46hN1eOXvLZkonWXNvQhpxuOVk7jyNFrmP41kELAg1'

# Select the drive on which Ubuntu and OpenStack will be installed in each node. Current assumption is
# that all nodes will be installed on the same device name
$install_drive          = '/dev/sda'

# The following variables can be used to configure the secondary repository. It is currently set to
# the mirror hosted by plumgrid-repo on LVM. It can be changed to any PPA. Make sure any PPA added
# here should be hosting the kernel version that is required.
$lvm_repo               = "deb http://${cobbler_node_ip}/plumgrid plumgrid ${release}"
$keyserver              = 'keyserver.ubuntu.com'
$recvkeys               = '437D05B5'

####### OpenStack Configuration ######

# OpenStack services credentials
$admin_tenant           = 'admin'
$admin_email            = 'root@localhost'
$admin_password         = 'nova'
$mysql_root_password    = 'nova'
$cinder_user_password   = 'cinder_pass'
$cinder_db_password     = 'cinder_pass'
$keystone_db_password   = 'keystone_db_pass'
$keystone_admin_token   = 'keystone_admin_token'
$nova_db_password       = 'nova_pass'
$nova_user_password     = 'nova_pass'
$glance_db_password     = 'glance_pass'
$glance_user_password   = 'glance_pass'
$rabbit_password        = 'rabbit_pass'
$rabbit_user            = 'rabbit_user'
$secret_key             = 'secret_key'
# switch this to true to have all service log at verbose
$verbose                = false

# Controller management ethernet and IP address
$controller_ip          = '1.1.1.1'

# Horizon fqdn
$horizon_fqdn           = '*'
# Neutron configuration
$neutron_user_password  = 'neutron_user_pass'
$neutron_db_password    = 'neutron_db_pass'
$allow_overlapping_ips  = 'true'

# Plumgrid neutron plugin configuration
$neutron_core_plugin     = 'neutron.plugins.plumgrid.plumgrid_plugin.plumgrid_plugin.NeutronPluginPLUMgridV2'
$pg_director_server      = $virtual_ip
$pg_director_server_port = "<PLUMgrid_Director_Port>"
$pg_username             = "<PLUMgrid_Director_Admin>"
$pg_password             = "<PLUMgrid_Director_Admin_Password>"
$pg_servertimeout        = "70"

####### Node Definitions #####
# This section is used to define the hardware parameters of the nodes which will be used
# for PLUMgrid. Cobbler will automate the installation of Ubuntu onto these nodes using
# these settings

node /build-node/ inherits master-node {

# Start Node Definition

cobbler::node { "pg-director01":   #■■ Director01の設定。複数台の場合はこのブロックをさらに追加。IPMIは省略可能。
    mac                 => "90:2b:34:da:a7:aa",
    ip                  => "11.1.1.2",
    ### IPMI Details ###
    # Change these 4 parameters to match the management console settings for your server
    power_address       => "192.168.242.121",
    power_user          => "admin",
    power_password      => "password",
    power_type          => "ipmitool",
    ### Advanced Users Configuration ###
    # These parameters typically should not be changed
    profile             => "precise-x86_64-auto",
    domain              => $::domain_name,
    node_type           => "director",
    preseed             => "pg-preseed",
  }

cobbler::node { "pg-edge01":   #■■ Edge01の設定。複数台の場合はこのブロックをさらに追加。IPMIは省略可能。
    mac                 => "90:2b:34:dc:d1:fe",
    ip                  => "11.1.1.3",
    ### IPMI Details ###
    # Change these 4 parameters to match the management console settings for your server
    power_address       => "192.168.242.121",
    power_user          => "admin",
    power_password      => "password",
    power_type          => "ipmitool",
    ### Advanced Users Configuration ###
    # These parameters typically should not be changed
    profile             => "precise-x86_64-auto",
    domain              => $::domain_name,
    node_type           => "edge",
    preseed             => "pg-preseed",
  }

cobbler::node { "pg-gateway01":   #■■ Gateway01の設定。複数台の場合はこのブロックをさらに追加。IPMIは省略可能。
    mac                 => "90:b1:1c:2f:a7:85",
    ip                  => "11.1.1.1",
    ### IPMI Details ###
    # Change these 4 parameters to match the management console settings for your server
    power_address       => "192.168.242.121",
    power_user          => "admin",
    power_password      => "password",
    power_type          => "ipmitool",
    ### Advanced Users Configuration ###
    # These parameters typically should not be changed
    profile             => "precise-x86_64-auto",
    domain              => $::domain_name,
    node_type           => "gateway",
    preseed             => "pg-preseed",
  }

cobbler::node { "controller01":   #■■ OpenStack Controllerの設定。複数台の場合はこのブロックをさらに追加。IPMIは省略可能。
    mac                 => "52:54:00:df:f1:20",
    ip                  => "192.168.1.229",
    ### IPMI Details ###
    # Change these 4 parameters to match the management console settings for your server
    power_address       => "192.168.242.121",
    power_user          => "admin",
    power_password      => "password",
    power_type          => "ipmitool",
    ### Advanced Users Configuration ###
    # These parameters typically should not be changed
    profile             => "precise-x86_64-auto",
    domain              => $::domain_name,
    node_type           => "controller",
    preseed             => "pg-preseed",
  }
### Repeat as needed ###

### End repeated nodes ###
}

### Node types ###

# Change build_server to the host name of your build node
node denali-lvm inherits build-node { }     #■■ 左の"Denali-lvm"をLVMのホスト名に変更。 例： 348lvm

# Change to Edge server
node /pg-edge/ inherits edge-compute { }

node /pg-director/ inherits director { }

node /pg-gateway/ inherits gateway-compute { }

node /controller/ inherits os-controller { }

########################################################################
### All parameters below this point likely do not need to be changed ###
########################################################################

### Advanced Users Configuration ###
# These four settings typically do not need to be changed
$node_dns       = "${cobbler_node_ip}"
$ip             = "${cobbler_node_ip}"
$dns_service    = "dnsmasq"
$dhcp_service   = "dnsmasq"

### Puppet Parameters ###
# These settings load other puppet components. They should not be changed
import 'plumgrid-lvm/cobbler-node'
import 'plumgrid-lvm/core'
</pre>

1. apt-get updateの実行
<pre>
$ apt-get update
</pre>
1. dnsmasqのインストール。他のシステムに影響しないよう、以下のようにインストール
<pre>
$ sudo /usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install dnsmasq
</pre>
1. puppetの適用
<pre>
$ puppet apply site.pp
(デバッグオプション: d Verboseオプション: v)
</pre>

[補足]

puppetがエラーなく終了したら、次の順で1台ずつインストールを完了させる。
<pre>
 1) DirectorN (複数ある場合は、すべてのDirectorのインストールを最初に行う)
 2) Controllerのインストール
 3) EdgeNのインストール (複数ある場合は、すべてのEdgeのインストールを行う)
 4) GatewayNのインストール (複数ある場合は、すべてのGatewayのインストールを行う)
</pre>
インストール進捗の確認方法(各端末にて)
<pre>
$ tail -f /var/log/syslog | grep puppet-agent
</pre>
"Finished catalog run in XXXX seconds" が出力されたら、インストール完了です。<br/>
Controllerについては、すべてのDirectorでpuppet-agentの処理が完了してから次に進んでください。
