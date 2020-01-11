To set up a cron job for a Sensor client on Raspberry Pi to periodically read sensor values and send them to remote service use the following commands:

**Edit** crontabfile to introduce task to be run by cron:

`crontab -e`

To define the time you can provide concrete values for **minute (m)**, **hour (h)**, **day of month (dom)**, **month (mon)**, and **day of week (dow)** or use **'*'** in these fields **(for 'any')**

`m h  dom mon dow   command`

For example, run a Sensor client every 5 minutes:

`*/5 *  * * *   python /home/pi/jarvis/Jarvis.SensorClient/run_sensorclient.py`

**View** scheduled tasks in crontabfile to be run by cron:

`crontab -l`


***

Source: https://www.raspberrypi.org/documentation/linux/usage/cron.md