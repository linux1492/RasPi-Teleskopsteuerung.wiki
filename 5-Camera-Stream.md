## Streaming Video/picture from Raspberry to remote computer: 

Having a headless RasPi and a laptop on the field seems the most comfortable way to interact with the telescope.
  
Using Raspivid or other programs that access the camera will block other applications like raspistill to grab a picture.

Using a raspistill JPG-stream (generated with timelapse) shows the actual preview with the given contrast/brightness/etc. settings. Fastest seems to be ~4 fps with 0,5 sec lag. That gives already a inadequate look and feel.

Not tested with higher resolutions but probably it lags even more.

When a picture should be stored, maybe the preview mode must stop and raspistill must be called again with the same parameters except a higher resolution.

CPU load is very low with all methods on a RPi 3

Here some working examples:

### Raspistill via TCP with netcat and ffmpeg (low fps, slow start)
This allows a preview of the image adjustments and to save pictures while running (not implemented here)  

Pi:
`raspistill -t 0 -tl 0 --exif none --thumb none --nopreview -w 800 -h 600 -q 50 -o - | nc -k -l 5000`

Client:
`mplayer -fps 30 -demuxer lavf ffmpeg://tcp://teleskop.local:5000`

### Raspivid via TCP with netcat and ffmpeg
The Pi waits for connection and will reconnect after loosing the connection to the client

Pi:
`raspivid -t 0 -w 800 -h 600 -rot 90 -ih -fps 25 -l -o - | nc -k -l 5000`

Client:
`mplayer -fps 30 -demuxer h264es ffmpeg://tcp://teleskop:5000`

### Raspivid via TCP just with netcat
Pi:
`raspivid -t 0 -w 800 -h 600 -rot 90 -ih -fps 25 -l -o - | nc -k -l 5000`

Client:
`nc teleskop.local 5000 | mplayer -fps 30 -demuxer h264es`


### Raspivid via UDP with netcat (fast but image glitches)
Client:
`nc -u -l -p 5000 teleskop.local | mplayer -fps 50 -demuxer h264es -`

Pi:
`raspivid --timeout 0 --width 800 --height 600 --framerate 25 --listen --inline --output - --rotation 90 --bitrate 5000000 | nc -u client.local 5000`

UDP does not check the order of send packets. TCP does.

### Streaming with UV4L to Webbrowser
This worked fine with ~0,5sec latency in the browser: [http://blog.cudmore.io/post/2019/12/14/Installing-uv4l-on-raspian-buster/](http://blog.cudmore.io/post/2019/12/14/Installing-uv4l-on-raspian-buster/)

Netcat can only stream from one computer to another. UV4L can stream to several. 