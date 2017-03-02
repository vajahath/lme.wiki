# Log level support

## Log levels have multiple purposes.

1. Help distinguish the importance of log messages
1. Control the amount of logging that occurs - Many people refer to this as volume control, where if there is too much information being let out at a certain log level, you can turn the dial down and get less logs.

## Control

You can specify which level you would like to set the volume dial at by setting the `LOG_LEVEL` environment variable to one of many values.

The values you can set are specified below in order of importance:

1. trace
1. info
1. success
1. warning
1. error
1. highlight
1. default

This means that if there are too many logs being displayed when `LOG_LEVEL` is set to `info`, you can set it to `error` to only display logs of levels `error`, `highlight` and `default`.