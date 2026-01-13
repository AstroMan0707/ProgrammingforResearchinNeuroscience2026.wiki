# Step-by-step instructions for connecting your Integrated Dev Environment (IDE) to Github
1a. If you are on Windows, I recommend installing Windows Subsystem for Linux (WSL).
    * Open Windows PowerShell and type in the command `wsl --install` (Default is Ubuntu, which I recommend)
    *  Upon restart, you will create username and password (this is for installing packages at admin level, so remember these)
1b. If you are on Mac, Linux is the default OS.

2. Open your terminal (in Windows, type wsl)
    * `ssh-keygen -t ed25519 -C "your_email@example.com"`
    * You will be prompted to select file to save this key into (default is ~/.ssh/ed24419). Use the default.
    * You will next be prompted for a passphrase. I recommend just pressing `ENTER` to avoid needing to remember another thing.

3. Open GitHub and navigate to your icon on the top right of the screen then select `Settings`

4. On the left side, look for `SSH and GPG keys`

5. Select `New SSH key`

6. Enter a title (can be anything but I recommend useful information like "name_laptop")
    * Key type = Authentication Key
    * Key:
        * In your terminal, go to your home directory (in windows powershell: `wsl ~`)
        * type in the command `cat /.ssh/id_ed215519.pub`
        * Copy the output and paste in the `Key` field on GitHub

7. Click `Add SSH key`


    



