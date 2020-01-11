To have web service Jarvis run when the Raspberry Pi boots there are a few possible solutions:
* [Cron / Crontab - Setting up scheduled tasks](https://www.raspberrypi.org/documentation/linux/usage/cron.md)
* [systemd - Configuration of systemd services to start scripts at booting](https://www.raspberrypi.org/documentation/linux/usage/systemd.md)
* [rc.local - Configuration of initialisation](https://www.raspberrypi.org/documentation/linux/usage/rc-local.md)

In this case **Cron/Crontab** has been chosen as preferred way.

To run a command every thime the Raspberry Pi starts up, write `@reboot`. For example:

`@reboot python /home/pi/jarvis/Jarvis.Svc/runserver.py &`

**Edit** crontabfile to introduce task to be run by cron:

`crontab -e`

**View** scheduled tasks in crontabfile to be run by cron:

`crontab -l`
