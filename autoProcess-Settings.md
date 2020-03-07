# Configuration Options for autoProcess.ini

## Converter
|Key|Type|Default|Description|
|---|---|---|---|
|ffmpeg|`str`|ffmpeg|Path to FFMpeg executable |
|ffprobe|`str`|ffmpeg|Path to FFProbe executable |
|threads|`int`|0|FFMpeg threads, corresponds to `-threads` parameter|
|hwaccels|`csv`|dxva2, cuvid, qsv, d3d11va|Approved FFMpeg hardware accelerators. Ignored if they are unavailable in the build of FFMpeg being used|
|hwaccel-decoders|`csv`|h264_cuvid, mjpeg_cuvid, mpeg1_cuvid, mpeg2_cuvid, mpeg4_cuvid, vc1_cuvid, hevc_qsv, h264_qsv|Approved FFMpeg hardware decoders. Ignored if hwaccel isn't found or unavailable in the build of FFMpeg being used|
|output-directory|`str`||Optional directory where created files are generated|
|output-format|`str`|mp4|Wrapped format corresponding to `-f` in FFMpeg|
|output-extension|`str`|mp4|File extension for created media|
|temp-extension|`str`||Temporary extension used while files are in process. Useful to prevent files from being scanned prematurely by outside software|
|ignored-extensions|`csv`|nfo, ds_store|Extensions to ignore during directory scans. Can be used for formats like `avi` or trash files|
|copy-to|`csv`*||Directories in which to make copies of final files, separated by `\|`|
|move-to|`str`||Directory in which to move final processed files|
|delete-original|`bool`|True|Delete original files|
|sort-streams|`bool`|False|Sort streams but language preferences and channels|
|process-same-extensions|`bool`|False|Run files with the same input and output extensions through the conversion process. Tagging is not effected. If after options are generated all streams are `copy` conversion will be skipped. Use with caution alongside universal audio and audio copy-original as tracks will keep replicating|
|force-convert|`bool`|False|Force conversion regardless of streams being in appropriate format|
|post-process|`bool`|False|Run post process scripts|
|preopts|`csv`||Additional comma separated FFMpeg options placed before main commands|
|postopts|`csv`||Additional command separated FFMPeg options placed after main commands|

## Permissions
|Key|Type|Default|Description|
|---|---|---|---|
|chmod|`int`|0644|Base 8 chmod value|
|uid|`int`|-1|User ID, `-1` for executing user. Supports environment variables|
|gid|`int`|-1|Group ID, `-1` for executing group. Supports environment variables|

## Metadata
|Key|Type|Default|Description|
|---|---|---|---|
|relocate-moov|`bool`|True|Relocate MOOV atom using QTFastStart. MP4 only|
|full-path-guess|`bool`|True|Use full path when guessing file information in manual.py|
|tag|`bool`|True|Tag files with metadata from TMDB. MP4 only|
|tag-language||`lang`|Tag language|
|download-artwork|`str`|poster|Download artwork and embed in media. `poster`, `thumb`, `True`, `False` are valid options|


        'Video': {
            'codec': 'h264, x264',
            'bitrate': 0,
            'crf': -1,
            'crf-profiles': '',
            'max-width': 0,
            'profile': '',
            'max-level': 0,
            'pix-fmt': '',
        },
        'Audio': {
            'codec': 'ac3',
            'languages': '',
            'default-language': '',
            'channel-bitrate': 256,
            'max-channels': 0,
            'prefer-more-channels': True,
            'filter': '',
            'sample-rates': '',
            'copy-original': False,
            'first-track-of-language': False,
            'allow-language-relax': True,
            'aac-adtstoasc': False,
            'ignore-truehd': 'mp4, m4v',
        },
        'Universal Audio': {
            'codec': 'aac',
            'first-track-only': False,
            'move-last': False,
            'filter': '',
        },
        'Subtitle': {
            'codec': 'mov_text',
            'codec-image-based': '',
            'languages': '',
            'default-language': '',
            'encoding': '',
            'burn-subtitles': False,
            'download-subs': False,
            'download-hearing-impaired-subs': False,
            'download-providers': '',
            'embed-subs': True,
            'embed-image-subs': False,
            'embed-only-internal-subs': False,
            'attachment-codec': '',
        },
        'Sonarr': {
            'host': 'localhost',
            'port': 8989,
            'apikey': '',
            'ssl': False,
            'webroot': '',
        },
        'Radarr': {
            'host': 'localhost',
            'port': 7878,
            'apikey': '',
            'ssl': False,
            'webroot': ''
        },
        'Sickbeard': {
            'host': 'localhost',
            'port': 8081,
            'ssl': False,
            'apikey': '',
            'webroot': '',
            'username': '',
            'password': '',
        },
        'Sickrage': {
            'host': 'localhost',
            'port': 8081,
            'ssl': False,
            'apikey': '',
            'webroot': '',
            'username': '',
            'password': '',
        },
        'CouchPotato': {
            'host': 'localhost',
            'port': 5050,
            'username': '',
            'password': '',
            'apikey': '',
            'delay': 65,
            'method': 'renamer',
            'delete-failed': False,
            'ssl': False,
            'webroot': '',
        },
        'SABNZBD': {
            'convert': True,
            'sickbeard-category': 'sickbeard',
            'sickrage-category': 'sickrage',
            'couchpotato-category': 'couchpotato',
            'sonarr-category': 'sonarr',
            'radarr-category': 'radarr',
            'bypass-category': 'bypass',
            'output-directory': None,
        },
        'Deluge': {
            'couchpotato-label': 'couchpotato',
            'sickbeard-label': 'sickbeard',
            'sickrage-label': 'sickrage',
            'sonarr-label': 'sonarr',
            'radarr-label': 'radarr',
            'bypass-label': 'bypass',
            'convert': True,
            'host': 'localhost',
            'port': 58846,
            'username': '',
            'password': '',
            'output-directory': None,
            'remove': False,
        },
        'qBittorrent': {
            'couchpotato-label': 'couchpotato',
            'sickbeard-label': 'sickbeard',
            'sickrage-label': 'sickrage',
            'sonarr-label': 'sonarr',
            'radarr-label': 'radarr',
            'bypass-label': 'bypass',
            'convert': True,
            'action-before': '',
            'action-after': '',
            'host': 'localhost',
            'port': 8080,
            'ssl': False,
            'username': '',
            'password': '',
            'output-directory': ''
        },
        'uTorrent': {
            'couchpotato-label': 'couchpotato',
            'sickbeard-label': 'sickbeard',
            'sickrage-label': 'sickrage',
            'sonarr-label': 'sonarr',
            'radarr-label': 'radarr',
            'bypass-label': 'bypass',
            'convert': True,
            'webui': False,
            'action-before': 'stop',
            'action-after': 'removedata',
            'host': 'localhost',
            'ssl': False,
            'port': 8080,
            'username': '',
            'password': '',
            'output-directory': '',
        },
        'Plex': {
            'host': 'localhost',
            'port': 32400,
            'refresh': True,
            'token': '',