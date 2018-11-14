General recipe ...

```
function create-$PROJECT-svc {
svcname="$PROJECT.service"
if [ -f /etc/systemd/system/$svcname ]; then
	echo "Found existing unit file for $svcname. Cleanup."
	sudo systemctl stop $svcname
	sudo systemctl disable $svcname
	sudo rm /etc/systemd/system/$svcname
	sudo systemctl daemon-reload
	sudo systemctl reset-failed
fi

echo "Create unit file for $svcname."
# Write the service unit to a variable
read -r -d '' var1 << EOM
[Unit]
Description=$MY-DESCRIPTION
After=syslog.target

[Service]
User=octave
WorkingDirectory=/path/to/my/directory
ExecStart=/usr/bin/java -jar $PROJECT.war
SyslogIdentifier=$PROJECT
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
EOM

# Write the variable to the service file and tell systemd to reload its config
echo "$var1" | sudo tee /etc/systemd/system/$svcname > /dev/null && sudo systemctl daemon-reload

echo "Enable automatic startup"
# enable the service so it's starts automatically
sudo systemctl enable $svcname

echo "Starting $svcname..."
# start it up
sudo systemctl start $svcname

# show status
sudo systemctl status $svcname
}
```