### source code
https://github.com/wasit7/clubped/tree/master/150409

### /server/static
you can host static pages here

### /server/flask101.py
The simple flask server. To run server use "python flask101.py". Please make sure that your firewall allows ingress package from port 5000. To visit the index page use browser and open "localhost:5000"

### /server/bokeh_realtime.py
Another simple Bokeh real-time visualization. To run server locally, you have to start Bokeh service as a background process using "C:\Anaconda\Scripts\bokeh-server.exe". Once the process started, you will be able to visit "localhost:5006". But there is no animation running. To add visualization, you have to run the script "python bokeh_realtime.py". You will also need to change line 12 from 
output_server("line_animate",url='http://172.16.155.70:5006/') to output_server("line_animate")

### /server/boken_scatter02.py
A simple N-body simulation. The process is simply as in bokeh_realtime.py

### /server/flask_bokeh.py
Web visualization using Flask to receive requests from Arduino and real-time plotting to Bokeh service.  
 