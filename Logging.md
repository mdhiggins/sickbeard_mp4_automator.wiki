## Configuration

Logging settings may be configured using logging.ini in your `config` folder. Copy sample from `./setup/logging.ini.sample` or it will be created on first launch.

## Default Log Path
- Windows
  - `./config/sma.log`
- Non Windows
  - `/var/log/sma.log`

## Changing Log Path
Under `[handler_fileHandler]` in `logging.ini` modify the args line
- Default
  - `args = ('%(logfilename)s', 10000, 1)`
- Modified Example
  - `args = ('/home/logs/sma.log', 10000, 1)`