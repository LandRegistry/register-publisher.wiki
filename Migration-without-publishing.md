If we need to migrate registers into the system of record but don't want them being published to the feeder we need to change the publisher to publish to it's own queue and then purge that queue every 30 seconds. That can be done using the following steps.

1. Change the environment settings to ensure the outgoing queue has the same address as the incoming queue.

ssh into the Register Publisher machine and navigate to `/etc/supervisord.d`

Edit the register-publisher.ini file changing the OUTGOING_HOST_NAME to be the same as the INCOMING_HOST_NAME.

If you need to install nano use:
`sudo yum install nano -y`

(You may want to back the file up first using "cp register-publisher.ini register-publisher.ini.back")

The file should now look like this: (IP's, users and passwords changed for obvious reasons)

> `[program:registerpublisher]
> command=/opt/deployment/venvs/register-publisher/bin/python run.py
> directory=/opt/deployment/srv/register-publisher
> autostart=true
> autorestart=true
> user=deployment
> environment=SETTINGS="config.DevelopmentConfig",INCOMING_QUEUE_HOSTNAME="amqp://rabbituser:rabbitpassword@??.??.??.??:5672/",INCOMING_QUEUE=       "system_of_record",OUTGOING_QUEUE_HOSTNAME="amqp://rabbituser:rabbitpassword@??.??.??.??:5672/",OUTGOING_QUEUE="publish_queue"
> stopasgroup=true`

Now it's important to reload the supervisor settings for them to take effect: `sudo supervisorctl reload`

2. Set up a job to purge the queue every 30 seconds so it doesn't fill up the disk

ssh into the rabbitmq machine.

Set up a screen session `screen -S purge_job`
You will now be inside a screen session.

If you need to install screen use: `sudo yum install screen -y`

Now enter the following command (with correct usernames and passwords) and press enter:
`while true; do rabbitmqadmin -u user -p password purge queue name=publish_queue; sleep 30; done`

Every 30 seconds you should see a 'queue purged' message appear on the screen. 
You can now detach from the session with the following keyboard shortcut `ctrl+a+d`
The job will continue running in the background until you attach back to the session to stop it. To re-attach you need to enter `screen -r purge_job`

That's it. You can check the dashboard as migration is running to ensure the queue is purging regularly. When migration is finished you will need to reset the register-publisher.ini file back to it's original setting remembering to reload supervisor afterwards.
