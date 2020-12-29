## Run Custom Code

File location is `./config/custom.py`

Methods include

* `validation`
* `blockVideoCopy`
* `blockAudioCopy`

Sample is located in `./setup/custom.py.sample`

### Params for `validation`

* **MediaProcessor** object `mp`
* **MediaInfo** object `info`
* **String** path to file `inputfile`

Return value should be a `bool`. True is file should be considered valid, false to reject. File still may be rejected if it fails other checks in the analysis

### Params for `blockVideoCopy` and `blockAudioCopy`

* **MediaProcessor** object `mp`
* **MediaStreamInfo** object `stream`
* **String** path to file `inputfile`

Return value should be a `bool`. True if you want to block the stream from being copied, false to continue with normal script operation. Stream may not be copied if it fails other checks in the analysis.