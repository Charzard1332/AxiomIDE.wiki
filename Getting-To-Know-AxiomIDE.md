# Getting To Know AxiomIDE
Updated 2-13-26 22:30PM

## Main IDE
You will be greeted with this screen once you successfully create a project
<img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/c0223e1c-d175-4479-80ff-1e7cc1792a55" />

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