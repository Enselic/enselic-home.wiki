Safely run `adb logcat` without risking the terminal to get messed up due to control characters, e.g. when printing full OkHttp bodies which might be binary data:
```
adb logcat | LC_ALL=C sed 's/[^ -~]/?/g'
```

Sort log lines by date anywhere in the line:
```
sed 's/.*\([0-9]\{4\}-[0-9]\{2\}-[0-9]\{2\}\)\([ T]\)\([0-9]\{2\}:[0-9]\{2\}:[0-9]\{2\}\)\(.[0-9]\{6\}\)\?.*/\1T\3\4 \0/'
```

Run same test over and over to test stability:
```
% while true ; date ; do
    ./gradlew connectedDebugAndroidTest  '-Pandroid.testInstrumentationRunnerArguments.class=com.readly.client.IssueReaderUiAutomatorTest#read_next_dialog_sanity_check'
    cp -a Readly/build/reports ~/Desktop/reports-$(now)
    sleep 10
done
```