## Installation phonebook

1. Install phonebook using composer:
  `composer create-project anklimsk/internal-ldap-based-phonebook /path/to/phonebook`.
2. Copy applicaton files from `/path/to/phonebook`
  to VirtualHost document root directory, e.g.: `/var/www/phonebook`.
3. Navigate to the directory `app` application (`/var/www/phonebook/app`),
  and run the following command: `sudo ./Console/cake CakeInstaller`
  to start interactive shell of installer.
4. After the installation process is complete, in your browser go to the link
  `http://phonebook.fabrikam.com/settings` to change settings of application,
  where `http://phonebook.fabrikam.com` - base URL of installited Phonebook.
5. Fill in the fields in the `Authentication` group settings and click the `Save` button.
6. Login with user group member `Administrator` or `Human resources` and choose menu item
  `Employees` -> `Synchronizing information with LDAP server`.
  For synchronization subordinate employees repeat choose menu item.
7. To start a tour of the phonebook, select the menu item "?" on the home page.