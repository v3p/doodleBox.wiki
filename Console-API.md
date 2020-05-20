The console in DoodleBox is mainly used for file management. But it also lets you configure DoodleBox a bit.

# File management
## new([name])
Starts a new project. 

## load(name)
Loads a project.

## ls()
Shows you a list of all projects.

## newFile(name)
Creates a new .lua file in the current project. You don't have to have the .lua extension in the name.

## rename(name)
Renames the currently loaded project.

## delete(name)
**PERMANENTLY** deletes a project.

## openProjectFolder()
Opens the project folder in your OS

## export()
Exports the current project so it can run in Löve outside of DoodleBox.

# Configuration
## fontSize(pt)
Changes the font size for the console & the code editor

## safeHeight(height)
This one is for mobile. It sets a "safe height" that tells DoodleBox how low it can draw things. This is to account for the keyboard.

# Other
## reload()
Restarts DoodleBox.

## help()
Displays a list of some basic functions