**Prerequisites to install Playwright Fast suite Automation Suite **
 
    > download Git Bash {[https://git-scm.com/downloads}](https://git-scm.com/downloads%7D)
       > download Git Desktop {[https://desktop.github.com/}](https://desktop.github.com/%7D)
          >  download vscode {[https://code.visualstudio.com/download}](https://code.visualstudio.com/download%7D)
              >  download Nodejs
                    NodeJS version 18 {[https://nodejs.org/en/download/current}](https://nodejs.org/en/download/current%7D)
                        > Use NVM (Optional) (https://github.com/nvm-sh/nvm)
             >   Install PNPM
                    Install it using npm by running the following command;
                        <npm i -g pnpm>
 
 
            * Have object - Approved permission to This repo - https://github.com/sky-uk/firebolt-app-self-test
 
Setup
    > Open vscode
        > On Terminal, check Git --version (confirms you have GIT Installed on your computer)
            > cd .. (root folder) Or Cd / C:\Users\AAB10\Documents
                > mkdir C:\Users\AAB10\Documents\FastSuite
 
    >  Clone the FAST suite repo
            Git Clone https://github.com/sky-uk/firebolt-app-self-test  (Clone the FAST suite repo)
        > reboot after (Authenticating via Web)
           
            > install Dependencies
                    > from fast-suite-repo/→ <pnpm install>
                        > from fast-suite-repo/→ npx playwright install firefox
                            > $env:FIREBOLT_APP_NAME="paramountPlus" (no output or error expected)
 
                            before execution, ensure the folder path is changed to -- cd firebolt-app-self-test-main
 
 
Test Execution
    > run cmd <pnpm test>
        > Verify mock-firebolt is launched
 
            > on vSCODE, {app.config.json} file
                > Change the environment variable using the poweshell cmd/dfault for vscode (**$env:FIREBOLT_APP_NAME="paramountPlus"**) to the (FIREBOLT_APP_NAME) found in app.config.json
 
Run the tests and verify results
    > <pnpm report>
 
 
Important Documents / guide
    > https://etwiki.sys.comcast.net/pages/viewpage.action?spaceKey=RDKAR&title=FAST+Suite+Getting+Started+Guide
    > https://github.com/sky-uk/firebolt-app-self-test#running-test-suite
    > https://github.com/sky-uk
 
 
    C:\Users\AAB10\OneDrive - Sky\Documents\firebolt-app-self-test-main>