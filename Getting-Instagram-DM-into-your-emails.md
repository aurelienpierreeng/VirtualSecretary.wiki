Instagram is a major pain in the ass since it went from a casual Instamatix-like microblogging app to a business-oriented influencer/influencee advertising platform that still wants to rely 100% on the mobile app paradigm. While this makes it practically a must-have for most businesses and brands, managing customers through IG direct messages diverts your work into one more channel, which is, by design, not integrated into the rest of your tools, such that you spend maximum time on IG platform. No way.

While Instagram allows you to get emails notifications for new comments, you can't get direct messages (DM) as well (which makes zero sense from an usability perspective, but is another proof that IG doesn't aim at serving you). I will present here a *Virtual Secretary* workflow to duplicate comments and DM from Instagram into your IMAP mailbox.

# Requirements

This uses the [Facebook Graph API for Instagram](https://developers.facebook.com/docs/instagram-api), which imposes that:

1. You have one Instagram [Business](https://help.instagram.com/502981923235522) or [Creator](https://help.instagram.com/2358103564437429) account (aka not the regular customer account),
2. You have a Facebook page for your business,
3. You have a Facebook account that has admin rights on that page,
4. Your Facebook business page is [linked](https://help.instagram.com/570895513091465) to your Instagram Businesse/Creator account,
5. You need to [create an app](https://developers.facebook.com/apps/create/) for your business in order to allow the members of your organization to use it (it will not be published for general use):
    1. Under "type", choose ["Business"](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/app-types) (as of 2022, API v15) or any account type allowing access to Graph API for Instagram and Messenger,
    2. Choose the Business account linked to your Facebook page,
    3. Add the following products to your app:
        1. Instagram Graph API,
        2. Facebook Login,
        3. Messenger.
    4. Facebook will nag you about getting your app reviewed to allow the permissions (read-write access to IG messages, etc.) you need, but that's only if you plan on making your app publicly available. As long as only the app owner uses it, you are fine (as of 2022 — may change in the future).

Note that:

1. Accessing your IG DMs is actually done through your FB account, so you need both accounts alive,
2. Linking your FB page to your IG account can only be achieved through the IG mobile app, not on the website (I spent 30 min hitting walls before figuring it out),
3. Linking your IG account to your FB page **from** your FB page doesn't work (again, 30 min lost there).

# Set-up

1. Install the Python package `PySide6`: `pip install PySide6` (it provides the Qt binders for the GUI window)
2. Call `python src/facebook-login.py`. This will prompt an user-friendly config assistant allowing you to connect to your FB account to grant access to your app and setup permissions. You need to grant all requested permissions on your pages for your app. This practically means getting an authentification token, along with the ID of your FB page and IG account. 
3. If everything goes well, a new config file called `instagram.ini` will be created in the same folder as your `src/facebook-login.py`, with everything we need, looking like :

```ini
[instagram]
access_token = XXXXXXX
data_access_expiration_time = 1675362365
expires_in = 0
state = EWZw0pzq8bLmC6PqQ4B20L66MHH7vg
expires_at = 1667586366.0085597
client_id = XXXXXX
business_id = XXXXXXX
instagram_business_account = XXXXXX
```

4. Copy and paste the content of the `instagram.ini` file above in the `settings.ini` file of the relevant email directory. If your *Virtual Secretary* instance runs on a remote server, you can generate the token locally on your desktop and copy-paste the IG credentials on your server. 
5. This token is valid only for 4 months (typically), so you will need to renew it in the future following the same procedure.

Notes:

* The config assistant aims at providing a basic yet user-friendly way of retrieving the IDs of accounts. It does not check all possible corner cases, does not protect users from themselves and works only if all the requirements above have been met. If it doesn't work, you have messed up somewhere and need to check that your FB account has the proper management permissions over the FB business page, the FB business page is properly linked to an IG business account, etc.
* The access token fetched by the assistant is like a password, you need to store it securely, not post it in forums, questions or post screenshots containing it.

# Use

TODO.