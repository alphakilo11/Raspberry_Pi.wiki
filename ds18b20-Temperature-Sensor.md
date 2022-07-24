`location = '/sys/bus/w1/devices/' + ds18b20 + '/w1_slave'`

`with  open(location) as tfile:`

  `text = tfile.read()`

yields this result, which is inexplicable to me. It doesn't seem to change over time, so I assume it's a hardware address or config settings.
`ad 01 4b 46 7f ff 0c 10 b3 : crc=b3 YES`
`ad 01 4b 46 7f ff 0c 10 b3 t=26812`