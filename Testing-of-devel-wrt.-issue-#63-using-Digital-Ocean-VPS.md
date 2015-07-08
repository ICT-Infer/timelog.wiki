These are notes relating to the development process and are not of use to anyone but the developers of timelog-core.

Create a droplet on Digital Ocean. Use `uuidgen` to pick hostname.

Log in as root on the droplet, then fix locales and install sudo, log out.

```
dpkg-reconfigure locales
```

```
apt-get install sudo
```

```
exit
```

Log back in on the droplet and continue.

```
wget -N https://github.com/saas-by-erik/timelog-core/raw/8b3f049a1a0010ed39414559954807c8c86f5b22/scripts/timelog-install.bash
sed -i "s@\(git clone\) \(https://github.com/erikano/django-timelog.git timelog/\)@\1 -b devel \2 \&\& cd timelog/ \&\& git reset --hard 8b3f049 \&\& cd ..@" timelog-install.bash
bash ./timelog-install.bash
```

```
systemctl enable timelog.service
systemctl start timelog.service
shutdown now ; exit
```

Snapshot droplet as `django-timelog@devel@0.3.7-30-g8b3f049`.

Log back in.

```
wget -N https://raw.githubusercontent.com/saas-by-erik/timelog-core/devel/scripts/timelog-core-up.bash
bash ./timelog-core-up.bash
```