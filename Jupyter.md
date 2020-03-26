## Jupyter notebook 

### magic commands / functions in iPython 

Can only run on Jupyter notebook or colab. VSCode interactive window cannot properly interpret magic functions because they are not python command. 


## Google colab 

### runtime 
**Step 1: Install Jupyter**

Install Jupyter on your local machine.

**Step 2: Install and enable the `jupyter_http_over_ws` jupyter extension (one-time)**

The `jupyter_http_over_ws` extension is authored by the Colaboratory team and available on GitHub.

```
pip install jupyter_http_over_ws
jupyter serverextension enable --py jupyter_http_over_ws
```

**Step 3: Start server and authenticate**

New notebook servers are started normally, though you will need to set a flag to explicitly trust WebSocket connections from the Colaboratory frontend.

```
jupyter notebook \
  --NotebookApp.allow_origin='https://colab.research.google.com' \
  --port=8888 \
  --NotebookApp.port_retries=0
```  
 
Once the server has started, it will print a message with the initial backend URL used for authentication. Make a copy of this URL as you'll need to provide this in the next step.

### runtime correction 

Were you using Colaboratory from a different browser or user profile than your local Jupyter instance?

This extension uses Jupyter's [token authorization flow](https://jupyter-notebook.readthedocs.io/en/stable/security.html), which sets an authorization cookie in your browser. If the cookie isn't present when Colaboratory attempts a connection, you'll see behavior like you described.

To help prevent issues like these from cropping up, you could start your Jupyter server using the `--no-browser` flag and open the provided link that appears in the terminal from the same browser that you currently have Colaboratory open in.

Example:
```
jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' \
  --port=9090 --no-browser
```

### line magic function 
