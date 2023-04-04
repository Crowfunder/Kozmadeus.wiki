**User Interfaces** are usually single-file scripts taking file name(s), template type and other options as input. It's basically an API for Kozmadeus.

They import and call `Main()` from [main.py](https://github.com/Crowfunder/Kozmadeus/blob/main/main.py), but they do not affect the importing process afterwards. They also provide access to various components such as template restoring or update checker. They can implement their own methods of error and status message handling.

# User Interface Structure
There's no general UI structure, it doesn't even have to be a Python script. All that matters is that it calls `Main()` from [main.py](https://github.com/Crowfunder/Kozmadeus/blob/main/main.py) with all the necessary arguments. 

**Main() Input Arguments:**
- `file_names`: **List** of file names, even if it's a single file it has to be a list
- `template`: **String** with the chosen template filename, i.e. "template_articulated"
- `no_export_file`: **Bool** making `Main()` return the output as list of args dicts instead of writing to template file
- `strip_armature_tree`: **Bool** making `Main()` strip the entirety of `bone_tree` data, refer to Armor Import Method from Usage 

# Bundled User Interfaces

## Graphical User Interface [[gui.py]](https://github.com/Crowfunder/Kozmadeus/blob/main/gui.py)
![Kozmadeus GUI](https://cdn.discordapp.com/attachments/955809154105217124/1087831846961815722/image.png)

**Kozmadeus GUI** is based on [PySimpleGUI](https://www.pysimplegui.org/en/latest/) library. It's kept relatively simple (perhaps crude) so that most users don't get confused and/or overwhelmed, while keeping its high versatility. It also provides access to many **predefined hotkeys**, so that power users can get efficient with the workflow.

*Could it be prettier? Maybe, but I shit you not I'm no graphic designer. If you want a better GUI look then make a pull request.*

**Some of the not-so-very-obvious GUI elements have tooltip explanations once you hover your mouse over them.**

The GUI is divided into 3 main sections:
- Importing Options (left) [Input]: All settings and options related to importing
- Console Output (right) [Output]: As the name states, Kozmadeus log output with status messages and errors for everything the program entails
- Menubar Options (top): Additional options related to Kozmadeus itself

### Importing Options
Top to bottom options:
- `Browse`: Select file/files to be imported and added to "Selected Files"
- `Options`: Section for options related to the importing process, optional `Main()` arguments
<br>-`Strip Armature Tree`: Strips the data of the armature tree, retaining the remaining armature data however
<br>**Note:** Necessary for Armor Import Method, see Usage
- `Output Type`: Type of SKxml template to use when importing
<br>-`Articulated`: Used for most cases, default
<br>-`Static`: Used most notably for importing armors

### Console Output
Composed of a read-only textbox and a button.  The textbox labeled "Console" mirrors most of the Stdout output and some of the GUI options output. The "Clear Console" button does exactly what it says, it clears the Console textbox.

Important to note that it also has a normally invisible indicator of importing process exit status, right to the "Clear Console" button. The status is set to either "Done" or "Error" once the importing process is done.
### Menubar Options
File:
- `Open`: Select file/files, same as `Browse` button
- `Clear Queue`: Clears the list of selected files

Edit:
- `Clear Console`: Clears Console Output box contents, same as the button

Options:
- `Modules`: List all installed Modules along with their metadata
- `Restore Files`: Restore necessary template files 
- `Check for Updates`: Check for updates, literally

Help:
- `About`: Display some info about Kozmadeus, credits and links
- `Manual`: Opens this documentation
- `Report a Bug`: Opens [Issues](https://github.com/Crowfunder/Kozmadeus/issues) tab on Github repo page


### Hotkeys
Hotkeys are predefined and there's no way to modify them (without modifying the source) as Kozmadeus doesn't store any settings.
| Function   | Hotkey 
| ------------- | -------
|  Open a File  | Ctrl+O 
| Clear File Queue | Ctrl+Q 
| Clear Console   | Ctrl+R
| Submit Files   | Enter


## Command Line Interface [[cli.py]](https://github.com/Crowfunder/Kozmadeus/blob/main/cli.py)

    cli.py [-h] [-t {articulated,static}] [-s] [--no-file] [--restore-files] [--skip-update] [--modules-list] [--strip-armature-tree]
              files_list [files_list ...]
**Kozmadeus CLI** is rather crude and meant for people who really need it instead of GUI. Aside from usual Kozmadeus functionality it provides access to outputting the raw import data to stdout (i.e. when you want to do sth else with it, instead of having it written to SKxml). 
*I'll be honest I've no idea what else to write here, below explanations of all the options, taken directly from* `--help`.

Positional Arguments:
-  `files_list`: **(Required)** Input the files to process

Options:
-  `-h, --help`: Show help message and exit
-  `-t, --type {articulated,static}`: Output model type choice
                        <br>- `articulated`: Used for most cases, default
                        <br>- `static`: Used most notably for importing armors
-  `-s, --silent`: Disable all command line messages
<br>**Note:** Does not apply for unhandled exceptions
-  `--no-file`: Output raw data, no write to xml files
<br>**Note:** This argument also implies --silent
- `--restore-files`: Restore templates on start
- `--skip-update`: Skip update check on start
-  `--modules-list`: List all installed modules
-  `--strip-armature-tree`: Strip armature tree data
<br>**Note:** Necessary for reimporting armors utilizing the pc model armature.
