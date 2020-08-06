Now, open Terminal (Mac) or Command Prompt (Windows) by searching for it by name on your computer. On Mac, the search icon is located at the top right of the screen and on Windows, the search icon is located at the bottom left. Windows users can also hit the Windows key and type `cmd`. 

If you are a Windows user, you will want to make sure Docker has actually started.  To do this. Hit the small up arrow next to where your Wifi and volume icons are located.  Hover over the small whale icon for Docker, and if it is running, it will say “Docker is running”.  If it says anything else, hit the Windows key or hit the Windows icon in the bottom-left of your screen and type Docker.  Then select Docker or Docker Desktop.  This will start up Docker. 

Once it has opened, type `docker run -p 8888:8888 jupyter/datascience-notebook` and hit enter. It should look like this: 

```
U:\>docker run -p 8888:8888 jupyter/datascience-notebook
Executing the command: jupyter notebook
[I 22:13:24.483 NotebookApp] Writing notebook server cookie secret to /home/jovyan/.local/share/jupyter/runtime/notebook_cookie_secret
[I 22:13:24.978 NotebookApp] JupyterLab extension loaded from /opt/conda/lib/python3.8/site-packages/jupyterlab
[I 22:13:24.978 NotebookApp] JupyterLab application directory is /opt/conda/share/jupyter/lab
[I 22:13:24.980 NotebookApp] Serving notebooks from local directory: /home/jovyan
[I 22:13:24.980 NotebookApp] The Jupyter Notebook is running at:
[I 22:13:24.980 NotebookApp] http://f96470f594f1:8888/?token=28d122f94097ce601e31c20d080f870e7cd35b332230da75
[I 22:13:24.980 NotebookApp]  or http://127.0.0.1:8888/?token=28d122f94097ce601e31c20d080f870e7cd35b332230da75
[I 22:13:24.980 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 22:13:24.984 NotebookApp]

    To access the notebook, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/nbserver-6-open.html
    Or copy and paste one of these URLs:
        http://f96470f594f1:8888/?token=28d122f94097ce601e31c20d080f870e7cd35b332230da75
     or http://127.0.0.1:8888/?token=28d122f94097ce601e31c20d080f870e7cd35b332230da75
```

 

Next, open your browser and in the search bar, type “http://localhost:8888/?token=”, and then copy the token generated and paste it. Windows users can copy and paste the token code directly from the command line into the address bar if you wish by dragging and copying with Ctrl+C.

You should now see a Jupyter home page.