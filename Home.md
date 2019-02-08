### What is pam-accesscontrol?
pam-accesscontrol is a PAM-module to help to manage access to host. As easily as possible.

It's implemented in Python and uses pam-python library.

It's easily configurable via config file. No service reload or something like this is needed.
Depend on configuration, it can inform you about every new SSH-connection established by specific user or group of users (LDAP is supported) and ask you (PyQt5 uses for that) for allowing access to host.

### Download area
* [Stable packages](https://software.opensuse.org//download.html?project=home%3AAlexander_Naumov%3Apam-accesscontrol&package=pam-accesscontrol)
* [Unstable packages](https://software.opensuse.org//download.html?project=home%3AAlexander_Naumov%3ADEV-pam-accesscontrol&package=pam-accesscontrol)

### Offsite links
* [Packaging OBS project DEV](https://build.opensuse.org/project/show/home:Alexander_Naumov:DEV-pam-accesscontrol)
* [Packaging OBS project Stable](https://build.opensuse.org/project/show/home:Alexander_Naumov:pam-accesscontrol)
* [pam-python by Russell Stuart](http://pam-python.sourceforge.net)