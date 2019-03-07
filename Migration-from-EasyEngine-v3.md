We are still working on the automated migration script from EasyEngine v3 to WordOps, it should be available soon.

## Previous PHP versions support

To avoid issues during the migration, we haven't overwrited the previous Nginx configurations.
This way, if you have some sites still running with PHP 5.6 or PHP 7.0, installing WordOps should not impact them, and you will be free to perform the migration to PHP 7.2 later.

## Cleaning up EEv3

At first you can backup previous EasyEngine installation with the following command : 

```bash
tar -I pigz -cvf $HOME/ee-backup.tar.gz /etc/ee /var/lib/ee /usr/lib/ee/templates
```

Then, you can remove EE configurations and packages : 

```bash
 rm -rf /etc/ee /var/lib/ee /usr/lib/ee /usr/local/bin/ee /etc/bash_completion.d/ee_auto.rc
 rm -rf /usr/local/lib/python3.6/dist-packages/ee-3.*
```

The last step is removing outdated PHP versions : 

```bash
    apt-get -y autoremove php5.6-fpm php5.6-common --purge
    apt-get -y autoremove php7.0-fpm php7.0-common --purge
    apt-get -y autoremove php7.1-fpm php7.1-common --purge
```