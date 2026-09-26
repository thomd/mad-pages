# az(1)

Login to _private account_ via device code in browser:

    az login --use-device-code

Login to _company_ with _admin account_ (**ADM User**) which has subscriptions (the option --use-device-code was disabled for company accounts by Arvato):

    az login

Login to _company_ with _user account_ (**M365 User**) which has no-subsrciptions (here Subscription-Id is then the same as Tenant-Id):

    az login --allow-no-subscriptions







