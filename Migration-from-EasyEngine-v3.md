Migration from EasyEngine v3 is now handled by WordOps install script.
Here some additional informations : 

## Previous PHP versions support

To avoid issues during the migration, we haven't overwrited the previous Nginx configurations.
This way, if you have some sites still running with PHP 5.6 or PHP 7.0, installing WordOps should not impact them, and you will be free to perform the migration to PHP 7.2 later.

## Cleaning up EEv3

EasyEngine v3 configuration backup is automatically performed by WordOps install script but if you don't need previous php version anymore, you can remove them  : 

```bash
apt-get -y autoremove php5.6-fpm php5.6-common --purge
apt-get -y autoremove php7.0-fpm php7.0-common --purge
apt-get -y autoremove php7.1-fpm php7.1-common --purge
```