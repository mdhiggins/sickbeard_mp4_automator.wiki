Windows users may need to wrap python scripts for Deluge in a batch file depending on how they have python installed and their PATH settings

Example

```bat
<Path to python.exe> <Path to delugePostProcess.py> %1 %2 %3
```

```bat
C:\python\python3.exe C:\SMA\delugePostProcess.py %1 %2 %3
```

Obviously please use the correct paths for your system