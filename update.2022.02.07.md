# PRODUCTION
    ### https://shop.skyjack.com/
    /var/www/shop.skyjack.com/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.82               7.87              SECURITY UPDATE available
 Chaos tools (ctools)                   7.x-1.19           7.x-1.20          Update available
 CKEditor (ckeditor)                    7.x-1.21           7.x-1.22          Update available
 Colorbox (colorbox)                    7.x-2.15           7.x-2.16          SECURITY UPDATE available
 Entity API (entity)                    7.x-1.9            7.x-1.10          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Rules (rules)                          7.x-2.12           7.x-2.13          Update available
 Session API (session_api)              7.x-1.0-rc1        7.x-1.0           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Token (token)                          7.x-1.8            7.x-1.9           Update available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                             module
```

# DEVELOPMENT
    ### https://skyjackshop.bwired.support/
    /var/www/skyjackshop.bwired.support/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.82               7.87              SECURITY UPDATE available
 Chaos tools (ctools)                   7.x-1.19           7.x-1.20          Update available
 CKEditor (ckeditor)                    7.x-1.21           7.x-1.22          Update available
 Colorbox (colorbox)                    7.x-2.15           7.x-2.16          SECURITY UPDATE available
 Entity API (entity)                    7.x-1.9            7.x-1.10          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Rules (rules)                          7.x-2.12           7.x-2.13          Update available
 Session API (session_api)              7.x-1.0-rc1        7.x-1.0           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Token (token)                          7.x-1.8            7.x-1.9           Update available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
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

    drush8 pm-update drupal -y

    drush8 pm-update ctools -y
    drush8 pm-update ckeditor -y
    drush8 pm-update colorbox -y
    drush8 pm-update entity -y
    drush8 pm-update rules -y
    drush8 pm-update session_api -y
    drush8 pm-update token -y

# GIT WORKFLOW
```
    vim .gitignore
        # Ignore configuration files that may contain sensitive information.
        sites/*/settings*.php

        # Ignore paths that contain user-generated content.
        sites/*/files
        sites/*/private

    git init
    git add .
    git remote add origin https://github.com/rafael-bwired/shop.skyjack.git
    git commit -am '[*] Production'

    ### DEV
    git checkout -b dev-update.2022.02.07
    git push -f origin dev-update.2022.02.07

    ### PRD
    git checkout -b prd-update.2022.02.07
    git push -f origin prd-update.2022.02.07

    git add . && git commit -am '[*] UPDATES drush8 pm-update drupal -y'

    git add . && git commit -am '[*] UPDATES
    drush8 pm-update ctools -y
    drush8 pm-update ckeditor -y
    drush8 pm-update colorbox -y
    drush8 pm-update entity -y
    drush8 pm-update rules -y
    drush8 pm-update session_api -y
    drush8 pm-update token -y'


    rm -rf .git*
```

# IN CASE OF ERROR EXECUTE
```
    drush8 watchdog-show --severity=error --tail
```

# ERRORs
```
    361947  07/Feb 14:39  error  php   Error: Unsupported operand types in form_builder() (line 1823 of /var/www/skyjackshop.bwired.support/public_html/includes/form.inc).
        ## ERROR: Unsupported operand types in form_builder() (line 1820 of /var/www/skyjackshop.bwired.support/public_html/includes/form.inc).

    ## SOLUTION (dev): vim includes/form.inc
                search line 1820
        /* $element += array(
            '#required' => FALSE,
            '#attributes' => array(),
            '#title_display' => 'before',
        );*/

        $element = array_merge(array(
            '#required' => FALSE,
            '#attributes' => array(),
            '#title_display' => 'before',
          ), $element);

    ## SOLUTION (prd):
        cp -r /var/www/skyjackshop.bwired.support/public_html/includes/form.inc /var/www/shop.skyjack.com/public_html/includes
```
