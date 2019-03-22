# Preface
Due to how the .dat files are protected under CCP's EULA, There is no way for me to get any information from the `core_user` files in order to see what characters are linked to it. Therefore, I have concocted a way to detect accounts by using the last modified date on the file. Since every time a client is launched and loaded, the account file does get updated, I am able to find the latest modified file. With a little user input, the application will be able to show which characters are on what accounts, and will allow for easier copying of account settings file.

# Linking
To start the linking process, make sure all eve clients are closed. It is imperative that no clients are running, or there is a chance it could link the the wrong account. After this, select the `Link` button at the top.

![](https://i.imgur.com/k6gmy6K.png)

Now this next sequence will be a little more involved than the previous steps. In the drop downs, select up to 3 characters that are on the same account.

![](https://i.imgur.com/NJQC0B8.png)

Once you have selected the characters, open the account that has the selected characters on it. Make sure it has the same profile as the one that you have currently selected in the top right corner

![](https://i.imgur.com/Hy5m0ZY.png)

Once the client loads to the main screen, it should be ready to go, but press `ESC`, change a setting or two, wait a few seconds, and then revert the changes. This should make your account .dat file modified so that my program can detect it. You can now close the client. Once that's done, press the button that says `Press Me!`. This will now link those characters to the last modified account. These values will persist on any folder/profile you select, so this will only have to be done once per account.

![](https://i.imgur.com/Io6GOTZ.png)