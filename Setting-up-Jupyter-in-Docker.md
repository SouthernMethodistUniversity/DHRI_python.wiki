Now, open Terminal (Mac) or Command Prompt (Windows) by searching for it by name on your computer. On Mac, the search icon is located at the top right of the screen and on Windows, the search icon is located at the bottom left. Windows users can also hit the Windows key and type “cmd”. 

If you are a Windows user, you will want to make sure Docker has actually started.  To do this. Hit the small up arrow next to where your Wifi and volume icons are located.  Hover over the small whale icon for Docker, and if it is running, it will say “Docker is running”.  If it says anything else, hit the Windows key or hit the Windows icon in the bottom-left of your screen and type Docker.  Then select Docker or Docker Desktop.  This will start up Docker. 

Once it has opened, type “docker run -p 8888:8888 jupyter/datascience-notebook” and hit enter. It should look like this: 

 

 

Next, open your browser and in the search bar, type “http://localhost:8888/?token=”, and then copy the token above boxed in red and paste it. Windows users can copy and paste the token code directly from the command line into the address bar if you wish by dragging and copying with Ctrl+C.  In this example, the search bar should look like: 

 

 

Then, hit Return 

The screen should look like this:  

A close up of a logo

Description automatically generated 

Now, click on Upload and navigate to the Text_Mining_Python folder and open the file named "textmining_python.ipynb" 