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

**example text commad**

`mosquitto_pub -h localhost -t "spi/led" -m "{ \"led_0\": { \"brightness\": 50, \"red\": 50, \"green\": 0, \"blue\": 0 }, \"led_1\": { \"brightness\": 50, \"red\": 0, \"green\": 50, \"blue\": 0 }, \"led_2\": { \"brightness\": 50, \"red\": 0, \"green\": 0, \"blue\": 50 }, \"led_3\": { \"brightness\": 50, \"red\": 20, \"green\": 50, \"blue\": 100 } }"`