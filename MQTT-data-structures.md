### json `spi/led`

`{
  "led_0": {
    "brightness": 50,
    "red": 50,
    "green": 0,
    "blue": 0
  },
  "led_1": {
    "brightness": 50,
    "red": 0,
    "green": 50,
    "blue": 0
  },
  "led_2": {
    "brightness": 50,
    "red": 0,
    "green": 0,
    "blue": 50
  },
  "led_3": {
    "brightness": 50,
    "red": 20,
    "green": 50,
    "blue": 100
  }
}`

**example text command**

`mosquitto_pub -h localhost -t "spi/led" -m "{ \"led_0\": { \"brightness\": 50, \"red\": 50, \"green\": 0, \"blue\": 0 }, \"led_1\": { \"brightness\": 50, \"red\": 0, \"green\": 50, \"blue\": 0 }, \"led_2\": { \"brightness\": 50, \"red\": 0, \"green\": 0, \"blue\": 50 }, \"led_3\": { \"brightness\": 50, \"red\": 20, \"green\": 50, \"blue\": 100 } }"`

### json `spi/reader/data/write`
`
{
  "data": [
    5,
    3,
    8,
    10
  ],
  "sector": 15
}
`

**example text command**

`mosquitto_pub -h localhost -t "spi/reader/data/write" -m "{\"data\":[5, 3, 8, 10],\"sector\":15}"`

### `json i2c/display`
`{
  "cmd": "write",
  "text": "ahoj, zkouška",
  "font": "Arial-10",
  "pos_x": 10,
  "pos_y": 2
}`

**example text command**

`mosquitto_pub -h localhost -t "i2c/display" -m "{\"cmd\":\"write\",\"text\":\"ahoj, zkouška\",\"font\":\"Arial-10\",\"pos_x\":10,\"pos_y\":2}"`