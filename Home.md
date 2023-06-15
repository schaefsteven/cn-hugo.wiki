# Daily Builds

Netlify’s scheduled functions are paywalled, so instead, a simple python script is run as a CRON job on my server. Script is located at `/mnt/pool0/steven/scripts/cn-daily-build-hook.py` The CRON job was created through the TrueNAS web interface. System Settings > Advanced > Cron Jobs