## Automatic Installation (Linux)

1. Login to Transmission server;
2. Execute the following command:

```
# cd /
# wget https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control.sh --no-check-certificate
# sh install-tr-control.sh
```

This script is based on the list automatically find Transmission Web Interface directory, if a match is found directory, the script will automatically download and install the latest content to the Web Interface directory;

If there is no matching directory, you will be prompted installation fails. Please try to manually install 