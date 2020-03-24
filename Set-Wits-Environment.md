# Set Wits Environment

## Add system environment path
For using Wits, Tizen Studio CLI binaries should be added to your `$PATH` for accessing to `tizen` and `sdb` command-line utilities.

- For **bash**:

    ```bash
        $ echo 'export PATH="$HOME/tizen-studio/tools/ide/bin:$PATH"' >> ~/.bash_profile
        $ echo 'export PATH="$HOME/tizen-studio/tools:$PATH"' >> ~/.bash_profile
    ```

- For **Ubuntu Desktop**:

    ```bash
        $ echo 'export PATH="$HOME/tizen-studio/tools/ide/bin:$PATH"' >> ~/.bashrc
        $ echo 'export PATH="$HOME/tizen-studio/tools:$PATH"' >> ~/.bashrc
    ```

- For **Zsh**:

    ```zsh
        $ echo 'export PATH="$HOME/tizen-studio/tools/ide/bin:$PATH"' >> ~/.zshrc
        $ echo 'export PATH="$HOME/tizen-studio/tools:$PATH"' >> ~/.zshrc
    ```

- For **Fish shell**:

    ```fish
        $ set -Ux fish_user_paths $HOME/tizen-studio/tools/ide/bin $fish_user_paths
        $ set -Ux fish_user_paths $HOME/tizen-studio/tools $fish_user_paths
    ```

***

## .witsconfig.json
```js
{
  "connectionInfo": {
    "recentlyBaseAppPath": ".",
    "baseAppPaths": [
      "."
    ],
    "width": "1920",
    "ip": "192.168.250.250",
    "port": 8498,
    "isDebugMode": false
  },
  "profileInfo": {
    "name": "yourProfileName",
    "path": "C:/tizen-studio-data/profile/profiles.xml"
  },
  "optionalInfo": {
    "proxyServer": "http://192.168.250.250:8080",
    "hostIp": "192.168.250.250"
  }
}
```

-   **connectionInfo** (mandatory)
    -   recentlyBaseAppPath [string] : Recently using project path. Let it be as a default. Wits is mainly run on your current project ex) "."
    -   baseAppPaths [array] : Paths of your working projects
    -   width [string] : Resolution
    -   ip [string] : TV Ip address
    -   port [integer] : TV port. It is generated randomly in Wits.
    -   isDebugMode [boolean] : Setting true, chrome inspector is launched automatically. / Setting false, nothing happened.
-   **profileInfo** (mandatory)
    -   name [string] : Tizen Studio Certificate Profile name
    -   path [string] : Tizen Studio Certificate Profile path
-   **optionalInfo** (optional)
    -   proxyServer [string] : In case you are behind proxy ex) http://192.168.250.250:8080
    -   hostIp [string] : Basically wits gets your pc ip address automatically, but use it in case you need to use your custom pc Ip.

*   on `Windows` and `MacOS` both, **Wits** recognises path segment only one separator(**`/`**).