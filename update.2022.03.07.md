# PRODUCTION
* > https://shop.skyjack.com/
* > /var/www/shop.skyjack.com/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.87               7.89              SECURITY UPDATE available
 Features (features)                    7.x-2.13           7.x-2.14          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                             module
```

# DEVELOPMENT
* > https://skyjackshop.bwired.support/
* > /var/www/skyjackshop.bwired.support/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.87               7.89              SECURITY UPDATE available
 Features (features)                    7.x-2.13           7.x-2.14          Update available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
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
    drush8 pm-update features -y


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
    git checkout -b dev-update.2022.03.07
    git push -f origin dev-update.2022.03.07

    ### PRD
    git checkout -b prd-update.2022.03.07
    git push -f origin prd-update.2022.03.07

    git add . && git commit -am '[*] UPDATES drush8 pm-update drupal -y'

    git add . && git commit -am '[*] UPDATES
    drush8 pm-update features -y
    '

    git add . && git commit -am '[*] UPDATES Resolved Error: Unsupported operand types in form_builder() (line 1823 of /var/www/skyjackshop.bwired.support/public_html/includes/form.inc).'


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

    PRD (to upload on github)
    root@ip-172-31-9-198:/var/www/techpub.skyjack.com/public_html# git status
    error: bad index file sha1 signature
    fatal: index file corrupt
    fatal: 'git status --porcelain' failed in submodule sites/all/modules/drupalexp/modules/dexp_animation

    rm -rf sites/all/modules/drupalexp/modules/dexp_animation/.git*
    rm -rf sites/all/modules/drupalexp/modules/dexp_layerslider/.git*
```
