https://code.visualstudio.com/docs

https://code.visualstudio.com/docs/languages/markdown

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
* Exit interpreter `exit()` or `quit()` or `Ctrl-Z plus Return`
* Switch to interpreter name base `conda activate base`

