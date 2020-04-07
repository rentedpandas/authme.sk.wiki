# Documentation
__What is AuthMe.sk?__

AuthMe.sk is a script for your Minecraft servers. Simple and easy to use, two-factor authentication can be enabled by with a quick configuration.
## How to Install
AuthMe.sk requires __FOUR__ dependencies. Without them, the script cannot function properly or at all. The download links to them can be found on the script's SpigotMC page.
- Skript v2.2 (dev versions might work, later versions have not been tested)
- skLib (use the latest version)
- skUtilities v0.9.2 (this is the latest version, v0.9.0 and v0.9.1 seem to work fine.)
- skQuery-lime 4.1.1 (this is so that check for updates can work; will not break the script.)
## Permissions
__authme.2fa__: Enables 2FA for a player, if the configuration setting is true.

__OP__: (no permission node) Allows OPs to reset a player's 2FA
## Commands
### v2.0
/2fa (key): Used to set up 2FA and authenticate future sessions

/2fareset: Reset a player's 2FA (OP usage only)
### v2.1dev1
/2faoverride: Override a player's set 2FA, if necessary (OP usage only)
## Getting Started
Ensure that authme.sk is loaded properly in the Plugins/Skript/scripts folder. A message should appear in the console that authme.sk has been successfully loaded.

Two-factor authentication is enabled by default when the script is loaded. If you wish to change this at any time, you can change this in Plugins/AuthMe/config.yml and setting KEY.Enable to false. (Do not use quotation marks.)

The recommended usage of the script is for server staff to use 2FA. The reasoning for this is that the player base of a server is generally young and inexperienced to use 2FA. If you decide to enable 2FA in server for all players, ensure that all players know how to set up 2FA (refer to documentation).

In addition, by enabling 2FA, server staff have the protection of in case of unauthorized access into a staff Minecraft account, the unauthorized user would not be able to access chat or commands typically used by staff.
## Player Set-Up
1. To set up 2FA, players should execute command _/2fa_.
2. This message will appear: 

> AuthMe » This server has enabled 2FA for the server. Please set it up now. /2fa

3. Why the above message appears is to confirm that the player would like to set up 2FA. If a player with the permission accidentally runs the command and does not want to set up 2FA at the moment, the process will not proceed, but players should be mindful that the next time they run the command /2fa, a secret will automatically be generated and the player will be required to contact a server administrator to reset their 2FA or continue setting up 2FA.
4. After executing /2fa again, the following messages will appear:
  
> AuthMe » Generating client secret...
  
> AuthMe » Saving secret...
  
> AuthMe » A secret has been successfully generated!

***

__In v2.1dev2 and earlier:__

> AuthMe » Please enter your secret into your two-factor authentication app: (a bunch of letters and numbers)

__In v2.1dev3:__

> AuthMe » Click here to copy to URL.

***

> AuthMe » Please execute the command /2fa (key) now to finish setting up 2FA.
  
> AuthMe » If you are encountering problems while setting up 2FA, please contact a server administrator.
  
> AuthMe » A default fail message will appear; please disregard the message below until you have executed /2fa (key).
  
5. The player setting up 2FA should now focus on the bunch of letters and numbers. This is the secret that a player must enter into their two-factor authentication app.

6. Examples of authentication apps include Google Authenticator, OTP Auth, etc. Typically, these authentication apps will ask for for the name, issuer, and (most importantly) secret in order to generate codes. The following credentials are recommended:
    * Name: Website of the server
    * Issuer: Name of the server
    * Secret: The client secret, which is the bunch of letters and numbers, __double-checked__ for typos
    * Time-based OTP (one-time password) is __mandatory__. (Counter-based OTP does not work.)
    
7. After the credentials are inputted into the app, OTPs will be generated at a specific time interval (depending on the authenticator). To check whether the secret was properly entered, the player should execute the command /2fa (key), the key being the OTP.
8. A message appears if 2FA was successfully set up:

> AuthMe » Authenticated!
  
9. A message appears if 2FA was not successfully set up:

> AuthMe » Incorrect code, please try again. /2fa (key)
  
10. The player has now set up 2FA. For every new login onto the server, they will be asked to authenticate their session.

### In case the player messes up...
OPs have the ability to reset a player's 2FA when needed. This can be done by executing _/2fareset (player)_ from console. A message will appear letting OPs know that a player's 2FA has been successfully reset:
> AuthMe » You have successfully reset (player)'s 2FA!

## Known Issues
* When 2FA is enabled, on the next login, a player will be blinded and slowed for an infinite amount of time until their session is authenticated. Players with access to the creative inventory can remove these effects by drinking a bucket of milk; however, commands and chat will still be disabled.
* If a player uses a resource pack, it can be difficult to distinguish the letters and numbers in the generated client secret. A future update would include generating a QR code with the client secret, or implementing a JSON that copies the text.
  * A temporary solution is to disable the resource pack when setting up 2FA or using a resource pack with a legible font to type in the secret.
  * In v2.1dev2, QR was attempted to be included, but resulted in an unstable release. Will __NOT__ be added to Github.
  * This has been resolved (?) with JSON in v2.1dev3. The resolution is to turn the secret into a URL and get rid of the "http://" part when pasting.
* New json.sk embedded in the authmedev2_3.sk (thank you Rezz!) spits out a WARN which can be **disregarded**.

> `[00:00:00 WARN]: [Skript] Possible name conflict of variables {m::%loop-index%} and {m::*} (there might be more conflicts). (authmedev2_3.sk, line 124: set {_m::%loop-index%} to "\"""# """')`
## Questions?
Please refer all questions to the script's discussion page on SpigotMC.

Thank you for your support!