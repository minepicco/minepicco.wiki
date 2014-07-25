認証情報の入力(野原OS環境ベースの例)

<pre>
# nova
export NOVA_USERNAME=   #ログイン時のID
export NOVA_PROJECT_ID=  #テナント名
export NOVA_PASSWORD=   #ログイン時のパスワード
export NOVA_HOST=   #OpenStackコントローラーの名前/IP

export NOVA_API_KEY=$NOVA_PASSWORD
export NOVA_URL=http://$NOVA_HOST:5000/v2.0/
export NOVA_VERSION=1.1
export NOVA_REGION_NAME=RegionOne

# glance
export OS_AUTH_USER=${NOVA_USERNAME}
export OS_AUTH_KEY=${NOVA_PASSWORD}
export OS_AUTH_TENANT=${NOVA_PROJECT_ID}
export OS_AUTH_URL=${NOVA_URL}
export OS_AUTH_STRATEGY=keystone
</pre>

Glanceのイメージ一覧取得
<pre>
$nova image-list
</pre>
フレーバー一覧取得
<pre>
$nova flavor-list
</pre>
テナントのネットワーク一覧取得
<pre>
$nova network-list
</pre>
インスタンスの作成(起動)
<pre>
$nova boot --flavor <フレーバーID> --image <イメージID> --nic net-id=<ネットワークID> <インスタンス名(任意)>

例:
nova boot --flavor c841448f-0c89-4f7d-8765-7a3dacecde88 --image 945edb15-1f20-476a-ad18-9bd7dd52b19c --nic net-id=7af4af7c-98eb-4e10-85e9-cf1c222a2945 Sample-machine01
</pre>
テナントのインスタンス一覧取得
<pre>
$nova list
</pre>
インスタンスの停止
<pre>
$nova stop <インスタンスUUID>

例:
nova stop 10ff0e08-fe75-48c5-994b-68dd9ef05559
</pre>
インスタンスの削除
<pre>
$nova delete <インスタンスUUID>

例:
nova delete 10ff0e08-fe75-48c5-994b-68dd9ef05559
</pre>

■サンプルシェルスクリプト：テナント scaleの1_scaleネットワーク配下にUbuntuを50VM作成する場合

https://github.com/minepicco/minepicco/blob/master/nova_vm_creation.sh
<pre>
#!/bin/bash

# nova
export NOVA_USERNAME=admin   #ログイン時のID
export NOVA_PROJECT_ID=test  #テナント名
export NOVA_PASSWORD=password   #ログイン時のパスワード
export NOVA_HOST=controller   #OpenStackコントローラーの名前/IP

# required params

network_name="scale_test"  #接続するネットワーク名
flavor_name="m1.tiny"   #利用するフレーバー名
image_name="Ubuntu12.04LTS"  #利用するイメージ名
creation_num=50   #作成する数
vm_name_prefix="Test_VM_"  #作成する仮想マシンの名前のプレフィックス値(この値の後ろに数字がつきます)

#--------------------------------------------------------
#------------------以下、変更不要------------------------
#--------------------------------------------------------
# nova
export NOVA_API_KEY=$NOVA_PASSWORD
export NOVA_URL=http://$NOVA_HOST:5000/v2.0/
export NOVA_VERSION=1.1
export NOVA_REGION_NAME=RegionOne

# glance
export OS_AUTH_USER=${NOVA_USERNAME}
export OS_AUTH_KEY=${NOVA_PASSWORD}
export OS_AUTH_TENANT=${NOVA_PROJECT_ID}
export OS_AUTH_URL=${NOVA_URL}
export OS_AUTH_STRATEGY=keystone

flv=`nova flavor-list | grep $flavor_name | cut -b 3-38`
img=`nova image-list | grep $image_name | cut -b 3-38`
nwk=`nova network-list | grep $network_name | cut -b 3-38`
i=0

while [ $i -ne $creation_num ]
do
    i=`expr $i + 1`
    nova boot --flavor $flv --image $img --nic net-id=$nwk $vm_name_prefix$i
    sleep 1
done
</pre>

■サンプルシェルスクリプト：上で作成したVMを停止または削除する場合

https://github.com/minepicco/minepicco/blob/master/nova_vm_stop_delete.sh
<pre>
#!/bin/bash

act=$1
echo $act

if  [ "$act" = "delete" ]; then
   echo "Deleting VMs...."
else
   if [ "$act" = "stop" ]; then
      echo "Stoppiong VMs"
   else
      echo "No parameter is specified."
      echo "Please specify [stop] or [delete]"
      echo "e.g. bash stop.sh stop"
      exit
   fi
fi


# nova
export NOVA_USERNAME=admin   #ログイン時のID
export NOVA_PROJECT_ID=test  #テナント名
export NOVA_PASSWORD=password   #ログイン時のパスワード
export NOVA_HOST=controller   #OpenStackコントローラーの名前/IP

# required params
creation_num=50   #停止/削除対象の数(0からこの数まで)
vm_name_prefix="Test_VM_"  #作成する仮想マシンの名前のプレフィックス値

#--------------------------------------------------------
#------------------以下、変更不要------------------------
#--------------------------------------------------------
# nova
export NOVA_API_KEY=$NOVA_PASSWORD
export NOVA_URL=http://$NOVA_HOST:5000/v2.0/
export NOVA_VERSION=1.1
export NOVA_REGION_NAME=RegionOne

# glance
export OS_AUTH_USER=${NOVA_USERNAME}
export OS_AUTH_KEY=${NOVA_PASSWORD}
export OS_AUTH_TENANT=${NOVA_PROJECT_ID}
export OS_AUTH_URL=${NOVA_URL}
export OS_AUTH_STRATEGY=keystone

i=1

while [ $i -le $creation_num ]
do
   task=`nova list | grep '| '$vm_name_prefix$i' ' | cut -d "|" -f 5 | cut -b 2-5`
   echo "Current task:"$task
   if [ "$task" = "None" ]; then
      uuid=`nova list | grep '| '$vm_name_prefix$i' ' | cut -b 3-38`
      nova $act $uuid
      echo "Executed. VM name: "$vm_name_prefix$i
      i=`expr $i + 1`
   else
      echo "waiting for existing tasks to be completed ..."
      if [ "$task" = "" ]; then
         echo "No VM named "$vm_name_prefix$i"was found. Skipping ..."
         i=`expr $i + 1`
      fi
      sleep 1
   fi
done


</pre>