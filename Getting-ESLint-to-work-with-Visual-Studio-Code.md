Using ESLint with Visual Studio Code is a great way to make sure your Pull Requests won't get flagged for having one little issue with spacing. Here's how to get ESLint to work right in your very own IDE so you can see errors that you make as you type. Note that you should only need to do this once.
### Requirements
- [Visual Studio Code](https://code.visualstudio.com/)
  - The [ESLint Package](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) for Visual Studio Code
- [npm](https://nodejs.org/)

### Steps to activate
1. Install all the software listed above.
2. With the project open in Visual Studio Code, open a Terminal (`Terminal -> New Terminal`).
3. In the terminal, type `npm install` and press enter.
4. After a few seconds, ESLint should be active in your editor. Test it out by, for example, deleting a semicolon at the end of a line. If you see a red squiggle under the formatting you just destroyed, congratulations! ESLint is now active!

### Troubleshooting
- `npm: Command not found`
  - Make sure you have installed npm properly from the link above (Windows + macOS) or from your distribution's package manager (Linux).
- `npm install` gives me some error about `package.json` or `package.lock.json`
  - Make sure you are running the command from the *root* of the project, not under a directory such as `/src`.