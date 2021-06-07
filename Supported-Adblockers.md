## Supported Adblockers
### Anti-cookie+sign up
uBlock Origin only. This can be installed in the AdGuard browser extension, but due to a strange syntax, parts of this list will not work.<br/>
AdBlock Plus will give you this error if you try to install it:

![AdBlock Plus error when installing Anti-cookie+sign up](https://raw.githubusercontent.com/iam-py-test/my_filters_001/main/Imgs/Screenshot%202021-05-20%20080136.jpeg) <br/>
Note: I have not and will not test any of the paid options or fake unmaintained forks of main adblockers, so you will have to test them yourself. I recommend using uBlock Origin, as my lists were designed for it, and it comes with many features other adblockers do not, and is free.
### Pornography Blocklist
uBlock Origin (recommended) or AdGuard works with the default list. You should use an alternative format for other extensions. <br/>
I will NEVER extend support to uBlock, uBlock Premium, or any other of those extensions because they are all unmaintained or malware. If you have one of these, you **should** uninstall it immediately.<br/>
To use as a HOSTS file, see [porn_hosts.txt in Alternative Lists](https://github.com/iam-py-test/my_filters_001/blob/main/Alternative%20list%20formats/porn_hosts.txt). If you plan on copying-and-pasting it into your HOSTS file or are using a application which does not support comments, or if you just want a smaller version, use [porn_pure_hosts.txt in alternate lists](https://github.com/iam-py-test/my_filters_001/blob/main/Alternative%20list%20formats/porn_pure_hosts.txt).<br/>
AdBlock plus will give you an error when installing this list. Also, AdBlock Plus does not allow full blocking of a domain, meaning if this list could be added, it _can not_ prevent you from visiting a porn domain or url.

### Antimalware
Supported in uBlock Origin and AdGuard.
To use as HOSTS, use [antimalware_hosts.txt in the alternate lists folder.](https://github.com/iam-py-test/my_filters_001/blob/main/Alternative%20list%20formats/antimalware_hosts.txt)

<br><br>A note about HOSTS format: While HOSTS format can be used in uBlock Origin, it is recommended that you use the normal list format instead, as it allows for url-level filtering and advanced syntax. Also, the HOSTS format is parsed differently by uBlock Origin, so you will have less protection. 