# Notes on a Webapp Server Odyssey - words to the wise.

Here's what I did, along with some things that worked, and some that didn't.

### 1. Background  
- We are running a GIS stack based on either Python 3.6 or 3.7, including `geopandas`, `rasterio`, `numpy` and `mapbox`. There are dependencies in these packages on `pyproj` and `GDAL libraries` which make these packages impossible (for me) to install with anything but `conda`. `pip` and `virtualenv` just cause package dependency errors.  
- Then we added in `flask` and `requests` to run our web server.  
- Added `mapbox` (python package) to run our interactive mapping service  
- `keras` / `tensorflow` for predictive modeling (model training is done asynchronously, but predictions are made based on real time user input and weather forecasts)  

###  2. Local operation  
- we used a pre-built `conda` environment, called `earth-analytics-python` to run the GIS stack successfully. Installing `flask`, `requests` and `mapbox` locally worked fine, and we could show the website and run the interactive web app on `127.0.0.0:5000` on our local machines.    

### 3. Webserver attempt #1  
- Run an AWS Elastic Beanstalk instance to serve our webapp. This attempt Failed on all fronts as I couldn't install the basic packages we needed.  

### 4. Webserver attempt #2  
- Run a `linux` image with `miniconda` on AWS EC2. This failed to install all of the packages, as well as some other issue I can't recall.  

### 5. Webserver attempt #3  
- Build a Docker image on my local machine that could be pushed up as a container to AWS EC2. First, I couldn't get the Docker image to run on my machine - i.e. I could get my stack installed, but couldn't figure out/remember how to expose the ports for testing. I then decided to try a pre-built docker image from the same earth-analytics-python people. I could use it without error, but again, installing flask and running the server was fruitless for testing. I even tried to save the modified container and port it to EC2 and see if it worked there, but it failed on save.  

### 6. Webserver attempt #4 - first successful web server / app!  
- I used an AMI image (Amazon Linux 2018.03 with official Anaconda) and built my GIS stack with `flask` and `mapbox` (relatively) easily. This worked on the server, so I added `gunicorn` to serve the web to `flask` as a wsgi (as `flask` can't be used in production), and then `nginx` to serve as reverse proxy server. The hard part in this attempt was finding out that the Linux flavor I was using was so old that there were very few posts/help about it on the web. It had none of the usual tools for monitoring services, and I ended up hacking a solution to run `gunicorn`/`flask` in the background with an old version of `supervisord`, then I used `sudo` to start/stop the `nginx` service. (Thanks to the #code-help channel in the iSchool slack). I was then able to place the git repo on the server so that new code (pretested) could be easily installed and version controlled. This made it relatively low maintenance for me. (kill `gunicorn`, stop `nginx` service, update site, then restart `gunicorn` and `nginx`).  

- The downside was that I couldn't install `keras`/`tensorflow` - the versions were incompatible and caused dependency errors, and the EC2 box I was running on kept either refusing to install or running out of memory. So.... on to  

### 7. Webserver attempt #5 - the FINAL (I hope) version:  
- I used the AWS DLAMI image (AWS deep learning AMI) which runs on an EC2 instance, but using a large compute node, and Ubuntu 18.04 - so a new(er) version of Linux (YAY!). Of course, that meant that I had to reinstall all the packages. Turns out that `conda` is available on the machine, but wouldn't install my geo stack (weird). I was about ready to give up, I even tried `conda` without dependency checking (dangerous) but then I tried pip install and it worked (thankfully).

- Now I have a `conda` environment with all my necessary packages. I set up the `gunicorn` and `nginx` the same way as in the 4th attempt. Some differences - `nginx` is much more integrated with ubuntu - so I had a tough time getting the right nginx.conf file to serve my app, but finally figured it out (this version has lots of SO help!). At this moment, I now only have left to figure out how to automate my environment change, `gunicorn` and `nginx` commands so that they happen whenever the server restarts. or at the least, to allow me to leave `gunicorn` running in the background (at the moment I have to leave an ssh window open with `gunicorn`/`flask` running).  