<h2>前提条件</h2>

- Controller,ComputeのOS: Ubuntu12.04.2 LTS<br/>
- インストール時のSoftware Option: Open SSHのみ<br/>
- NIC数: 各1枚<br/>
- リポジトリ: 最新を利用する(Stableの指定なし)<br/>

<h2>準備</h2>

<h5>キャッシュクリアとgitのインストール</h5>
<pre>
$ sudo apt-get update
$ sudo apt-get install git -y
</pre>

<h5>devstackソースの取得</h5>
<pre>
$ git clone https://github.com/openstack-dev/devstack.git
</pre>

<h5>localrc(設定ファイルの作成)</h5>
<pre>
$ cd devstack
$ vi localrc
</pre>

<h5>localrcその1 -- Controller用</h5>

<pre>
## Controller Host ##
HOST_IP=1172.1.1.10  #自分自身のIP
MULTI_HOST=True  #複数ホストの有効化の有無(0/1 or False/True)

## Network nova-network ##
FLAT_INTERFACE=eth0
FIXED_RANGE=10.0.0.0/24
FIXED_NETWORK_SIZE=4096
FLOATING_RANGE=172.1.1.0/24

## Leaving Default Services Enabled ##
#DISABLED_SERVICES=quantum

## Logs ##
LOGFILE=/opt/stack/logs/stack.sh.log
VERBOSE=True
LOG_COLOR=False
SCREEN_LOGDIR=/opt/stack/logs

ADMIN_PASSWORD=password
MYSQL_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_TOKEN=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
#FLOATING_RANGE=172.35.1.240/28

disable_service n-net
enable_service q-svc
enable_service q-agt
enable_service q-dhcp
enable_service q-l3
enable_service q-meta
enable_service neutron

#LIBVIRT_FIREWALL_DRIVER=nova.virt.firewall.NoopFirewallDriver

#Q_PLUGIN=ml2
enable_service q-lbaas
enable_service q-fwaas
#enable_service q-vpn

# Heat
#enable_service heat h-api h-api-cfn h-api-cw h-eng
# Ceilometer
#enable_service ceilometer-acompute ceilometer-acentral ceilometer-collector ceilometer-api
#CEILOMETER_BACKEND=mongo
# Swift
#enable_service s-proxy s-object s-container s-account

#SWIFT_HASH=$ADMIN_PASSWORD
#PRIVATE_NETWORK_NAME=Private_net1
#PUBLIC_NETWORK_NAME=external_net
</pre>

<h5>localrcその２ -- Compute用</h5>

<pre>
## Compute Host ##
#SERVICE_HOST_NAME=controller
SERVICE_HOST=172.1.1.10   #ControllerのIP
HOST_IP=172.1.1.11   #自分自身のIP
MULTI_HOST=1
## Network nova-network ##
FLAT_INTERFACE=eth0
FIXED_RANGE=10.0.0.0/24
FIXED_NETWORK_SIZE=256
FLOATING_RANGE==172.1.1.0/24
## Compute Node Services ##
#ENABLED_SERVICES=n-cpu,n-net,n-api,n-vol
ENABLED_SERVICES=n-cpu,n-net,n-api,n-vol,n-novnc,n-xvnc,rabbit,neutron,q-agt
#ENABLED_SERVICES=n-cpu,rabbit,neutron,q-agt
## API URIs ##
Q_HOST=$SERVICE_HOST
MYSQL_HOST=$SERVICE_HOST
DATABASE_HOST=$SERVICE_HOST
RABBIT_HOST=$SERVICE_HOST
GLANCE_HOSTPORT=$SERVICE_HOST:9292
KEYSTONE_AUTH_HOST=$SERVICE_HOST
KEYSTONE_SERVICE_HOST=$SERVICE_HOST
## Auth ##
ADMIN_PASSWORD=password
MYSQL_PASSWORD=$ADMIN_PASSWORD
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
SERVICE_TOKEN=$ADMIN_PASSWORD
## Logs ##
LOGFILE=/opt/stack/logs/stack.sh.log
VERBOSE=True
LOG_COLOR=False
SCREEN_LOGDIR=/opt/stack/logs

#Q_PLUGIN=ml2
#enable_service q-lbaas
#enable_service q-fwaas
#enable_service q-vpn
</pre>

<h5>devstackのインストール(最初にControllerで実行。完了後にComputeで実行)</h5>
<pre>
./stack.sh
</pre>

<h5>devstackのアンインストール</h5>
<pre>
./unstack.sh
</pre>
