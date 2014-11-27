### Tips

* [[Live Media Streamer|https://github.com/ua-i2cat/liveMediaStreamer]] MUST be installed in usr/local/ in order to use LMS webGUI.
* Web GUI tested on Google Chrome and Mozilla Firefox web browsers

### Rack server deployment

Only recommended for testing

    cd api
    rackup -p<port>

### Nginx server deployment

Recommended for non-testing purposes

Once the server is up the GUI is accessible using a web browser, introducing the server address in the browser bar (e.g localhost:9292). 
