# PRODUCTION:
    ### https://shop.skyjack.com/
    /var/www/shop.skyjack.com/public_html

```
 Name                                   Installed Version  Proposed version  Message
 CKEditor (ckeditor)                    7.x-1.19           7.x-1.21          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Views (views)                          7.x-3.24           7.x-3.25          Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                             module
```

# DEVELOPMENT:
    ### https://skyjackshop.bwired.support/
    /var/www/skyjackshop.bwired.support/public_html

```
 Name                                   Installed Version  Proposed version  Message
 CKEditor (ckeditor)                    7.x-1.19           7.x-1.21          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Views (views)                          7.x-3.24           7.x-3.25          Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                             module
```
    # NO UPDATE
        * popup_onload
        * ubercart
        * uc_ajax_cart
        * uc_fedex
        * dexp_animation

# COMMANDS EXECUTED
    drush8 pm-update ckeditor -y
    drush8 pm-update views -y

# GIT WORKFLOW
```
    vim .gitignore
    git init
    git add .
    git remote add origin https://github.com/rafael-bwired/shop.skyjack.git
    git commit -am '[*] Production'
    git add . && git commit -am '[*] UPDATES
    drush8 pm-update ckeditor -y
    drush8 pm-update views -y'

    git checkout -b master-update.2021.09.20

    git push -f origin master-update.2021.09.20

    rm -rf .git*
```

# IN CASE OF ERROR EXECUTE
```
    drush8 watchdog-show --severity=error --tail
```

# ERRORs
```
    No errors detected
```
