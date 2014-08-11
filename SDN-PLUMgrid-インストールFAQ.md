### Cobbler Server関連

<p><b>■OS再起動でCobbler serverが起動しない</b>
</p><p>CobblerサーバーはApacheとポート8140を共有します。
OSが再起動するとCobblerサーバー(puppet=Ruby)のプロセスが先に8140をつかんでしまい、apacheが起動しません。
この場合、既存のプロセスを一度Killしてからapacheを再起動する必要があります。
</p>
<pre class="_fck_mw_lspace">
 $ lsof +M -nPi&#160;:8140
 $ kill &lt;PID of process binded to port 8140&gt;
 $ service apache2 restart
 $ cobbler sync
 $ puppet apply site.pp
</pre>
<p><b>■Cobbler server puppetクライアント設定のリセット</b></p>
<p>
PXEブートをやり直したい時など、一度Cobblerサーバー側の設定をクリアする必要があります。</br>
※ Cobblerサーバーは一度bootイメージを配信したMACにはDHCP配布を行わないため、PXEブートしません。
</p>
<pre>
 $ chmod a+rx /etc/puppet/manifests/reset_node.sh
 $ cd /etc/puppet/manifests
 $ ./reset_node.sh controller01
 $ ./reset_node.sh pg-director01
 $ ./reset_node.sh pg-edge01
 $ ./reset_node.sh pg0-edge02
 $ ./reset_node.sh pg-gateway01
</pre>

