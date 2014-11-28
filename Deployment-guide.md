### Tips

* [[Live Media Streamer|https://github.com/ua-i2cat/liveMediaStreamer]] MUST be installed in usr/local/ in order to use LMS webGUI.
* Web GUI tested on Google Chrome and Mozilla Firefox web browsers

### Rack server deployment

Only recommended for testing

    cd api
    rackup -p<port>

### Nginx server deployment

Recommended for non-testing purposes.

First of all it is necessary to configure Nginx properly. A _nginx.conf_ file can be found in _.../livemediastreamerwebgui/api/nginx.conf.example_

After configuring it, execute this:
    
    sudo service nginx restart
    unicorn -c unicorn.rb -D

### Using the web front-end

Once the server is up, the GUI is accessible using a web browser, introducing the server address in the browser address bar. 

* Rack default port is 9292 (e.g localhost:9292)
* Nginx port is 80 (e.g localhost)
