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

## Video
|Key|Type|Default|Description|
|---|---|---|---|
|codec|`csv`|h264, x264|Approved video codecs. Codecs not on this list are converted to the first codec on the list|
|bitrate|`int`|0|Maximum bitrate for video in Kb. Values above this range will be down sampled. 0 for no limit
|crf|`int`|-1|CRF value, -1 to disable|
|crf-profiles|`csv`||Specify custom quality profiles based on input bitrate. Format is `source_bitrate:CRF:maxrate:bufsize`. Multiple profiles may be specified. If the source file's bitrate is greater than the `source_bitrate` that quality profile will be used. Example setting `0:17:4.5M:12M,4100:21:8M:24M,8000:23:10M:30M`. With this setting if a video file with a bitrate of 5000 was used, the profile `4100:21:8M;24M` would be used resulting in a CRF of 21, maxrate of 8M, and bufsize of 24M. These profiles override the simple single `video-crf` and `video-bitrate` setting|
|max-width|`int`||Maximum video width, videos larger will be down sized|
|profile|`str`||Video profile|
|max-level|`float`|0|Maximum video level, videos above will be down sampled. Format example is `4.1`|
|pix-fmt|`csv`||Supported pix-fmt list. Formats not on this list are be converted to the first format on the list|

## Audio
|Key|Type|Default|Description|
|---|---|---|---|
|codec|`csv`|ac3|Approved audio codecs. Codecs not on this list are converted to the first codec on the list|
|languages|`csv`||Approved audio stream languages. Languages not on this list will not be used. Leave blank to approve all languages|
|default-language|`str`||If audio stream language is undefined, assumed this language|
|channel-bitrate|`int`|256|Bitrate of audio stream per channel. Multiple by number of channels to get stream bitrate. Use 0 to attempt to guess based on source bitrate|
|max-channels|`int`|0|Maximum number of audio channels per stream. Streams with more channels will be down sampled|
|prefer-more-channels|`bool`|True|When sorting audio streams, prefer higher channel counts|
|filter|`str`||FFMpeg audio filter. Setting this will not allow copying audio streams|
|sample-rates|`csv`||Approved audio sample rates, rates not on the approved list will be converted to the first rate on the list|
|copy-original|`bool`|False|Always include a copy of the original audio stream|
|first-stream-of-language|`bool`|False|Only include the first occurrence of an audio stream of language|
|allow-language-relax|`bool`|False|If not valid audio languages are found, relax and include any languages|
|ignore-truehd|`csv`|mp4, m4v|Ignore trueHD audio streams for specific containers. Not supported in MP4 containers|

## Universal Audio
|Key|Type|Default|Description|
|---|---|---|---|
|codec|`csv`|ac3|Approved audio codecs. Codecs not on this list are converted to the first codec on the list|
|first-stream-only|`bool`|False|Only create a universal audio stream for the first audio stream encountered|
|move-after|`bool`|False|Move universal audio stream after the source stream|
|filter|`str`||FFMpeg audio filter. Setting this will not allow copying audio streams

## Subtitle
|Key|Type|Default|Description|
|---|---|---|---|
|codec|`csv`|mov_text|Approved subtitle codecs. Codecs not on this list are converted to the first codec on the list|
|codec-image-based|`csv`||Approved image-based subtitle codecs. Codecs not on this list are converted to the first codec on the list|
|languages|`csv`||Approved subtitle stream languages. Languages not on this list will not be used. Leave blank to approve all languages|
|default-language|`str`||If subtitle stream language is undefined, assumed this language|
|encoding|`str`||Subtitle encoding format|
|burn-subtitles|`str`||Burns subtitles onto video stream. Valid parameters are `true` / `any`, `false`, `default`, `forced`, `default, forced`. If a valid subtitle for burning is found this will force the video stream to be encoded (cannot copy). Internal subtitles are prioritized over external subtitles. This feature does not support image based subtitle formats|
|download-subs|`bool`|False|Attempt to download subtitles of your specified languages automatically using subliminal|
|download-hearing-impaired-subs|`bool`|False|Download hearing impaired subtitles using subliminal|
|download-providers|`csv`|Subliminal providers, leave blank to use default providers|
|embed-subs|`bool`|True|Embeds text based subtitles in the output video. External subtitles in the same directory will embedded. If false subtitles will be extracted|
|embed-image-subs|`bool`|False|Embed image based subtitles in the output video. Ensure you are using a container that supports image based subtitles|
|embed-only-internal-subs|`bool`|False|Limit embedding subtitles to only subs embedded in the source video|
|attachment-codec|`csv`||Approved codecs for attachments. Useful for fonts included with source video|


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