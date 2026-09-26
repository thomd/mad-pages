# az(1)

## Login

Login to private account via device code in browser:

    az login --use-device-code

Login to company with admin account ("ADM User") which has subscriptions (the option --use-device-code was disabled for company accounts by Arvato):

    az login

Login to company with user account ("M365 User") which has no-subsrciptions (here Subscription-Id is then the same as Tenant-Id):

    az login --allow-no-subscriptions







