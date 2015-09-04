Install:

```
apt-get update && apt-get upgrade
apt-get install -y iojs redis-server spamassassin unbound clamav-daemon
dpkg-reconfigure clamav-base
sed -i.bak -e 's/ENABLED=0/ENABLED=1/' /etc/default/spamassassin
sed -i.bak -e 's/CRON=0/CRON=1/' /etc/default/spamassassin
update-rc.d spamassassin enable
service spamassassin start

apt-get install -y p0f libpcap-dev
mkdir ~/p0f && cd ~/p0f
curl -O http://lcamtuf.coredump.cx/p0f3/releases/p0f-3.08b.tgz
tar -xzf p0f-3.08b.tgz 
cd p0f-3.08b/
./build.sh
cp p0f /usr/sbin/p0f 
cp p0f.fp /etc/p0f/p0f.fp
cp $HARAKA_INSTALL/contrib/ubuntu-upstart/p0f.conf /etc/init/
initctl start p0f

npm install -g maxmind-geolite-mirror
mkdir -p /usr/local/share/GeoIP
/usr/bin/maxmind-geolite-mirror
ln -s /usr/bin/maxmind-geolite-mirror /etc/cron.weekly/

cpan Mail::DKIM

```

