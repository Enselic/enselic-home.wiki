Safely run `adb logcat` without risking the terminal to get messed up due to control characters, e.g. when printing full OkHttp bodies which might be binary data:
```
adb logcat | LC_ALL=C sed 's/[^ -~]/?/g'
```
