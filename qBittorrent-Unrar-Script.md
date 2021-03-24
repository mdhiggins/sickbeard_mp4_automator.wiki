## Custom shell script that will extract files before executing

```
#!/bin/sh

torrentid=$6
torrentname=$5
torrentpath=$4
torrentrootpath=$3
torrenttracker=$2
torrentcategory=$1

pathextraction=/dwnldr/tor/extracted
pathconversion=/dwnldr/tor/converted

if [ "$torrentcategory" = "bypass" ]; then
	#echo "skipping this since it's in the bypass category"
	exit 0
fi

if [[ -d "$torrentrootpath" ]]; then
	#echo "$torrentrootpath" + " is a directory"
	mkdir "$pathextraction/$torrentname"
	mkdir "$pathconversion/$torrentname"
	/opt/qbittorrent/unrarall/unrarall -v -o "$pathextraction/$torrentname" "$torrentrootpath"
	extracted=$?
	wait $!
	if [ $extracted -eq 0 ]; then
		if [[ -n $(find "$pathextraction/$torrentname" -type f -size +50M) ]]; then
			/usr/local/bin/python3.8 /opt/mp4automator/qBittorrentPostProcess.py "$torrentcategory" "$torrenttracker" "$pathextraction/$torrentname" "$pathextraction/$torrentname" "$torrentname" "$torrentid"
		else
			/usr/local/bin/python3.8 /opt/mp4automator/qBittorrentPostProcess.py "$torrentcategory" "$torrenttracker" "$torrentrootpath" "$torrentpath" "$torrentname" "$torrentid"
		fi
	else
		/usr/local/bin/python3.8 /opt/mp4automator/qBittorrentPostProcess.py "$torrentcategory" "$torrenttracker" "$torrentrootpath" "$torrentpath" "$torrentname" "$torrentid"
	fi
	rm -rf "$pathextraction/$torrentname"
elif [[ -f "$torrentpath" ]]; then
	#echo "$torrentpath" + " is a file"
	/usr/local/bin/python3.8 /opt/mp4automator/qBittorrentPostProcess.py "$torrentcategory" "$torrenttracker" "$torrentrootpath" "$torrentpath" "$torrentname" "$torrentid"
fi

exit 0
```

## Relevant Settings
![qbit_downloads_config](https://user-images.githubusercontent.com/752262/112279766-9fa98680-8cc7-11eb-83d4-e6c01fba7403.jpg)

Thanks to [@johnwchambers](https://github.com/johnwchambers)