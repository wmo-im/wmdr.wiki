# Windows 10
## GitGUI
Problem|Solution
--|--
Fetch fails with "unable to access 'https://github.com/wmo-im/wmdr.git/': SSL certificate problem: unable to get local issuer certificate"|Start `cmd`, then `git config --global http.sslBackend schannel`