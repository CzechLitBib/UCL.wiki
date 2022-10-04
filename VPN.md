fix_route:
<pre>
#!/bin/bash
ip route del 0.0.0.0/1
ip route del 128.0.0.0/1
ip route add xxx.xxx.164.0/24 dev tun0
</pre>
client.ovpn:
<pre>
cipher AES-256-CBC
remote-cert-tls
auth-nocache
script-security 2
</pre>
openvpn:
<pre>
/usr/sbin/openvpn --cd /etc/openvpn/client --config client.ovpn --route-up fix_route --daemon
kill -s 'SIGTERM' $(pidof openvpn)
</pre>