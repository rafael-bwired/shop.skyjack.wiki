# PRODUCTION: 
### https://shop.skyjack.com/
    /var/www/shop.skyjack.com/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.80               7.82              SECURITY UPDATE available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                            module
```
# DEVELOPMENT:
### https://skyjackshop.bwired.support/
    /var/www/skyjackshop.bwired.support/public_html

```
 Name                                   Installed Version  Proposed version  Message
 Drupal                                 7.80               7.82              SECURITY UPDATE available
 Popup On Load (popup_onload)           7.x-1.2            7.x-1.3           Update available
 Store (ubercart)                       7.x-3.8            7.x-3.13          SECURITY UPDATE available
 Ajax Driven Cart (uc_ajax_cart)        7.x-1.x-dev        7.x-2.x-dev       Update available
 FedEx (uc_fedex)                       7.x-2.0+23-dev     7.x-2.x-dev       Update available
 Dexp Block Animation (dexp_animation)  Unknown            Unknown           Project was not packaged by drupal.org but obtained from git. You need to enable git_deploy
                                                                            module

                                                                                  module
``` 
   ## NO UPDATE
        * popup_onload
        * ubercart
        * uc_ajax_cart
        * uc_fedex
        * dexp_animation

# COMMANDS EXECUTED
    drush8 pm-update drupal -y

# IN CASE OF ERROR EXECUTE
    drush8 watchdog-show --severity=error --tail

# ERRORs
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

    ## ERROR: MISSING THESE COLUMN IN PEOPLE

        https://lh3.googleusercontent.com/fife/AAWUweVeza5-HKyS5ZZ0ztlVSCt2Uqk7fW7DAZ1KIKXaca5qI650N838rMshQHjAB5GI7Ka313z7MHQ1VLZbgH20BElVmnE-e2Rt5qVxAGMQqtOqBaJSjNDxDrWBjw--mRxlkr_V4NBFjznJ4YJx62u6l06l9awlxeP3nHc1U6P4-vjiNsZ0OBP-sZxzMcygR7YjSc7_Z30ljIsHzm8PyQEnQUFm705Viep_RVk9g74SKB9fmhuX7-Kb0VTytmWCMwt2Xeq7SH1-UmtnKIGgeajgveH_11hUCRqbCaHvGSESGmx2kg5CO91TPRsZ_VuFxpEo5voldEJ3sx_PXL97yX0VsKDmRzUniAmS646UEhBxfSU23jC9flvc3EUErZM-9d7MniUIgEzPYp0vyL1dDUhyvG8IbwEQ2AMbQZwu2iyWjpIX0WvEgB9SLxU_FoPhaZ0AnUw6Q8bHtLgaAf8b7I9ZTf-xUiDJTIP-3wCgDmmjBIHb2iQsruvCj4rbqt2Kk4WlD4vchhUHjtnuLsc3trFwrBrkQrZ9kLQ25FO8bF04nFcF0sJ6OBYin4AwH5Gs-oXs4au3jbAoLDTMRh_2-tU7sGNmSEVZKBv2cDgIV8b9qLaluhSzAVgNDLF6VBp8qG32KS5bwYQPOd8S7dYW9eKlF1f9Jfb-G97V73lQqz-4Lz2l_YkVA4802HWTUR6AI9cPk5KNGe5PPJmdF7bN6TgMUSJ5ZA7__NjFwYAhJg=w1017-h254?authuser=1

        ### issue resolved in task "Missing Budget balances"
            https://projects.zoho.com/portal/bwired#taskdetail/1566444000001344321/1566444000001400015/1566444000001400023

        ### SOLUTION:
                DEV
                    cp -r /home/shop.skyjack/repo/modules/user/user.admin.inc /var/www/skyjackshop.bwired.support/public_html/modules/user/
                PRD
                    cp -r /home/shop.skyjack/repo/modules/user/user.admin.inc /var/www/shop.skyjack.com/public_html/modules/user/
