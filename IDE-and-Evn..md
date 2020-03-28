## VSCode switching between editor and terminal 

While there are a lot of modal toggles and navigation shortcuts for VS Code, there isn't one specifically for "move from editor to terminal, and back again". However you can compose the two steps by overloading the `key` and using the `when` [clause](https://code.visualstudio.com/docs/getstarted/keybindings#_when-clause-contexts).

Open the keybindings.json from the editor: CMD-SHIFT-P -> Preferences: Open Keyboard Shortcuts File and add these entries:
```
// Toggle between terminal and editor focus
{ "key": "ctrl+`", "command": "workbench.action.terminal.focus"},
{ "key": "ctrl+`", "command": "workbench.action.focusActiveEditorGroup", "when": "terminalFocus"}
```

After adding above entries
```
// Place your key bindings in this file to override the defaultsauto[]
[
    {
        "key": "shift+t",
        "command": "python.execInTerminal"
    }

    // Toggle between terminal and editor focus
    { "key": "ctrl+`", "command": "workbench.action.terminal.focus"},
    { "key": "ctrl+`", "command": "workbench.action.focusActiveEditorGroup", "when": "terminalFocus"}
]
```
With these shortcuts I will focus between the editor and the Integrated Terminal using the same keystroke.

## Interpreter selection 
There are multiple ways to start a terminal or shell, ex. PowerShell, or other shells pointing to pre-loaded interpreter 
* Read–eval–print loop (REPL) `ctrl + shift + p`
* Activate interpreter named py37 `conda activate py37`
* Exit interpreter `exit()`
* Switch to interpreter name base `conda activate base`


## Anaconda 
Use for creating env only - all the packages including `ipython` are installed by `pip`, `conda`, or `conda-forge`
 
Don't install Jupyter Notebook which will crash the VSCode interpreter!!

 
### Stable versions
Bug - 2020 64 bit (32 bit not problem) does not work to win10 64 bit
* Anaconda3-2019.10-Windows-x86
* Anaconda3-2019.10-Windows-x86_64

## Nvidia cuda toolkit
Stick to 10.1 cuda and 10.2 not test yet. 
* cuda_10.1.243_win10_network

## Machine learning frameworks 

### PyTorch
Actually, PyTorch does not need cuda toolkit, it already contains everything in the package.
```
conda install pytorch torchvision cudatoolkit=10.1 -c pytorch
```

### TensorFlow 
To install the current release of CPU-only TensorFlow, recommended for beginners:
```
conda create -n tf tensorflow
conda activate tf
```

Or, to install the current release of GPU TensorFlow on Linux or Windows:
```
conda create -n tf-gpu tensorflow-gpu
conda activate tf-gpu
```

Or
```
conda install -c anaconda tensorflow-gpu
```

Or
```
conda install tensorflow-gpu
```

## Python packages 
numpy install for example 

### pip
```
pip install numpy
```
### conda
```
conda install numpy
```
```
conda install -c anaconda numpy
```

### Some suggested packages
* PASS NumPy installed
* PASS SciPy installed
* PASS matplotlib installed
* PASS PyTorch installed
* PASS tqdm installed

