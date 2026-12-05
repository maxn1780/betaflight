Changes compared to the original firmware:

SINGLE ETERNAL FILE: the firmware always writes to the file named
LOG_FILENAME (LOG.TXT by default). If the file does not exist it is
created; if it exists, data is appended to the end. The firmware never
creates new files. The only way to start a fresh log is to delete or
rename LOG.TXT on the card manually.

NO EEPROM: the file counter and baud rate storage have been removed.
The serial speed is set by the LOG_BAUD constant below, at compile time(default is 500000).

NO CONFIG.TXT: config file reading and writing have been removed.

SLEEP MODE REMOVED: the device no longer sleeps when idle. Idle current
is higher (~15mA instead of ~1.55mA), but this does not matter when
powered from the flight controller. Tail-of-log protection is kept:
the buffer is flushed to the card when idle for longer than
MAX_IDLE_TIME_MSEC, and once per MAX_TIME_BEFORE_SYNC_MSEC during a
continuous data stream.

It is strongly recommended to solder a 10–50 μF capacitor to the 3.3 V power line on the Openloger board (after the regulator).
