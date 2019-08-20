this is the nature of ZRAM, if your system was shutdown uncleanly you must fix it manually


this is howto:

* zpool import -a -m
* zpool remove zram0 zram1