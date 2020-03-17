After process of write command, some response is sended to topic `spi/reader/state`

Written state is in json format:

`{"write": {"sector": 0, "status": "NONE"}}`

where **sector** is number of the page which is currently written, **status** represent written state. Write state could be NONE, OK or NOK. 