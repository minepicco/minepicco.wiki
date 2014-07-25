またまたハードコーディング御免

1. ホスト名を$hostsアレイから読み出す
2. $VMアレイにあるVMを一つずつ、1.で読みだしたホストにvMotion
3. 次のホスト名を$hostsアレイから読み出す
4. 全ホスト繰り返したら、最初に戻る

https://github.com/minepicco/minepicco/blob/master/VM_auto_vMotionn_vc.ps1

<pre>
Connect-VIServer -Server ＜vCenterのIP＞ -User ＜ユーザー名＞ -Password ＜パスワード＞

$i=0
$u=100 #イテレーションの回数

$hosts=@("＜host01＞","＜host02＞","＜host03＞","＜host04＞")
$VMs=@("＜VM01＞","＜VM02＞","＜VM03＞","＜VM04＞")

Do
{
  $v=0
  Do
  {
    $n=0
    Do
    {
      Write-Host "ターゲットホスト: "$hosts[$v]
      Write-Host "ターゲットVM: "$VMs[$n]
      Get-VM -Name $VMs[$n] | Move-VM -Destination $hosts[$v]
      $n ++
    } Until ($n -eq 4)
    $v ++
  } Until ($v -eq 4)
  $i ++
} Until ($i -eq $u)
</pre>
