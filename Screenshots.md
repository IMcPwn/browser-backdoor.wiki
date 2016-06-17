# Screenshots of the console

The blank space in the pictures where it looks like there is missing text are redacted unique identifiers for sessions.

- The command line console with default configuration.

    ![https://github.com/IMcPwn/browser-backdoor/wiki/images/BbsConsole.png](images/BbsConsole.png)

- The help screen (text will change over time).

    ![https://github.com/IMcPwn/browser-backdoor/wiki/images/BbsHelp.png](images/BbsHelp.png)

- What it looks like when a session is opened (3 in this case).

    ![https://github.com/IMcPwn/browser-backdoor/wiki/images/BbsSessionOpen.png](images/BbsSessionOpen.png)

- Sending a command to all sessions (as seen by session ID -1). (The syntax has changed a bit, you would now just type 2 + 2, return is not valid).

    ![https://github.com/IMcPwn/browser-backdoor/wiki/images/BbsCommandAllSessions.png](images/BbsCommandAllSessions.png)

- Targeting a specific session then taking a screenshot of the client. (The syntax has changed a bit. You would now type exec screenshot instead of exec modules/screenshot.js).

    The screenshot will be saved as a base64 encoded string in a .txt file as shown because it it so large (over 190,000      characters). To view the image you will need to delete everything in front of the one comma in the text file, then base64      decode the result. Save that as a .png file and you will have a screenshot at the maximum resolution of the client!

    ![https://github.com/IMcPwn/browser-backdoor/wiki/images/BbsScreenshot.png](images/BbsScreenshot.png)