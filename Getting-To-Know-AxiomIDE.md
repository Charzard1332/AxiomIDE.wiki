# Getting To Know AxiomIDE

## Main IDE
You will be greeted with this screen once you successfully create a project
<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/1fbd377f-9b95-4434-9bb6-f07b6491a2ae" />

Upon opening the main IDE you see that the application has added a `.axiomide` folder

<img width="132" height="31" alt="image" src="https://github.com/user-attachments/assets/b7597fc8-a901-430e-b7a3-04397089ed8f" />

Just like Visual Studio or JetBrains Rider the `.axiomide` folder contains layout, and theme configurations!

### Solution Explorer
The Solution Explorer holds the current project files laying them out in a TreeNode view! You can right click on a folder or file to view more options
<img width="460" height="778" alt="image" src="https://github.com/user-attachments/assets/864c0de1-e601-40a1-a8fa-f2c81f11a4aa" />

### Core Editor
The Core Editor holds the actual code to the current .cs file
Code Editor Features:
- Custom IntelliSense
- Inline autocomplete and full OmniSharp LSP
- Inline error squiggles / hover to view error or warning
- Auto indent on {}
<img width="1279" height="587" alt="image" src="https://github.com/user-attachments/assets/cc651aed-2f5d-4f81-8334-faab28068375" />

### Top Bar (Right)
This area of the IDE will show you Project Configuration, Current File:, Current Language:, LSP Runners, and the build sequence!
<img width="843" height="47" alt="image" src="https://github.com/user-attachments/assets/435b9736-f525-4f69-8ad3-e3088c711bfc" />

## Command Palette (Ctrl+Shift+S)
Just like Visual Studio and JetBrains, Axiom comes fit with a command palette for easier/quicker actions making workflow simpler!
<img width="920" height="613" alt="image" src="https://github.com/user-attachments/assets/12b589e0-3033-4c54-9d69-503d703631d1" />

## Tool Window
The Tool Window lets the user see the built-in console, problems, and terminal
<img width="1279" height="261" alt="image" src="https://github.com/user-attachments/assets/d178f074-9f86-4c9c-ba0d-f757e8a95b13" />

## WinForms Designer
Since its not possible to port over the Visual Studio Designer I built my own WinForms designer! To access the designer you must be in a WinForms project and have a .Designer.cs file. Either use File->WinForms Designer or use Command Palette view action to open it!
<img width="1885" height="992" alt="image" src="https://github.com/user-attachments/assets/542d07b8-31f7-4cd9-a24f-ea0e7bc40303" />

## Version Control Systems Tab
As of version `1.2.1` Axiom now has the **Git** version control coded in, allowing users to make commits and more!
<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/c08cfde0-3a09-45ab-82db-63d88b45f8e4" />

## NPM Package Manager
Version `1.2.1` introduces the NPM package manager where users can search and install NPM packages directly from a search query! When you are making a C# project the NPM package manager will become a NUGET package manager utilizing the same functionality as the NPM package manager.
<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/34c1cc33-e1b8-4d1b-8c03-0d61f83acae0" />

The package manager will also show you documentation on the chosen package! If you can't see all of the package manager tab you can undock it and pull it up in a new window to view the whole tab!
<img width="1916" height="712" alt="image" src="https://github.com/user-attachments/assets/095debfa-9803-4b96-94a5-080db184c58c" />

## VSX Extension System
Version `1.2.1` also introduces the .vsix or VSX extension system marketplace! This allows users who have used **Visual Studio Code** to add their extensions to Axiom! All extensions work the same way in Axiom as they do in **Visual Studio Code**!
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/d4d99844-44db-4cff-999d-fe28abb0ab47" />

## Terminal
The Axiom terminal system currently uses the Windows PowerShell to run commands and execute projects/files. This will be updated to also work with Windows Command Line Interface (CMD) soon!
<img width="1287" height="211" alt="image" src="https://github.com/user-attachments/assets/8808c30c-6eef-41a9-8710-6d02b28f8e33" />