# Storage Requirements
Make sure you have enough space on your SD card! I have a 16GB card with Raspbian Lite installed on it. (Which takes up just over 1 GB) You'll need plenty of space for the Scratch image!

# Prerequisites
First you're going to need to install node/npm:  
`wget https://node-arm.herokuapp.com/node_latest_armhf.deb`  
`sudo dpkg -i node_latest_armhf.deb`  
  
Next, make sure you have git installed:
`sudo apt-get install git`

Also make sure you have your Pi's IP address at hand! Grab a sticky note and write it down! Make sure to use the _local_ address, it should look something like `192.168.1.XXX`.

# Downloading Scratch
Now we can get to the nitty-gitty:
`git clone https://github.com/llk/scratch-www.git`

# Starting it up
First navigate to the repository's directory:  
`cd scratch-www`  

Now we can install npm to the repository:  
`npm install`  
If it crashes at this point, try doing this:  
`npm rebuild node-sass`  

Next, we'll let npm build the repository:  
`npm run build`  

Finally, we let it run!  
`npm start`

