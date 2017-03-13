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

## Creating Shortcuts

- Create hide.js

```javascript
var objShell = new ActiveXObject('WScript.Shell');
var args = [];
for (var i = 0; i < WScript.arguments.length; i++) {
  args[i] = WScript.arguments(i);
}
var cmd = '"' + args.join('" "') + '"';
objShell.run(cmd, 0, true);
```

## Run linux programs!

- Create shortcut

```
C:\Windows\System32\wscript.exe C:\users\Santa\hide.js C:\Windows\System32\bash.exe -c "export DISPLAY=:0.0; terminator"
```

