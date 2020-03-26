## Jupyter notebook 



## Google colab 

Were you using Colaboratory from a different browser or user profile than your local Jupyter instance?

This extension uses Jupyter's [token authorization flow](https://jupyter-notebook.readthedocs.io/en/stable/security.html), which sets an authorization cookie in your browser. If the cookie isn't present when Colaboratory attempts a connection, you'll see behavior like you described.

To help prevent issues like these from cropping up, you could start your Jupyter server using the `--no-browser` flag and open the provided link that appears in the terminal from the same browser that you currently have Colaboratory open in.

Example:
```
jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' \
  --port=9090 --no-browser
```

