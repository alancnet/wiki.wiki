# X Windows on Bash on Ubuntu on Windows 10

## Ubuntu on Windows 10

[Installation Guide](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)

- Run Bash on Ubuntu on Windows as Administrator so it can do things like Ping

## DBus

```
sudo sed -i 's$<listen>.*</listen>$<listen>tcp:host=localhost,port=0</listen>$' /etc/dbus-1/session.conf
```

## X Windows

- Install and run [vcXsrv](https://sourceforge.net/projects/vcxsrv/)

```
echo "export DISPLAY=:0.0" >> ~/.bashrc
```

Run linux programs!