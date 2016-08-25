# Settings

Copy the following files to `.vscode` directory under the root directory.

- settings.json
```json
// Place your settings in this file to overwrite default and user settings.
{
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false
}
```

- launch.json
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to Chrome",
      "type": "chrome",
      "request": "attach",
      "port": 9222,
      "webRoot": "${workspaceRoot}",
      "sourceMaps": true,
      "diagnosticLogging": true
    }
  ]
}
```

# Debugging

- Run `npm run test:debug` to start debugging
- Run `npm run watch:buildTest` in another terminal for incremental builds
- Install vscode-chrome-debug extension: https://github.com/Microsoft/vscode-chrome-debug
- In a terminal, launch Chrome with remote debugging enabled: `/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222`
- Open the page to debug in the launched Chrome, usually it is `http://localhost:9876/debug.html`
- Open `http://localhost:9222` in another browser and check that the page to debug displayed first
- Launch `Attach to Chrome` configuation from VSCode
- Refresh the page in Chrome with remote debugging enabled to run tests
