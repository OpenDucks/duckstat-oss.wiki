# MAJOR UPDATE 🥳 

The update v1.2.4.0 will be the first Release of DuckStat-OSS for you to use completly risk-free!

ETA: September 2020


# Changelog

**Added:**

- Data now saved in DataBase (MySQL)
- Automated setup script (installation folder)
- Added [tokens](#tokens)
- Added Site [settings](#settings)

**Modified:**

- app3.ini: `page_title` moved to DataBase
- README.md: added Requirement: MySQL DataBase

**Removed:**

- app.ini and app1.ini files removed.

# What's new at all?

Well, we've deployed a pretty huge update. We thought it would be quite stressy with so much files, since we want DuckStat-OSS as lightweight as possible.

But here are our three biggest implementions for this update.

## Tokens

Tokens for much stronger security.
But how do they work?

**[human-friendly version]**

You can imagine the token as a passport. Let's assume you are trying to change something on your site. Everytime you do so, your request will get an token from the DataBase.
From there on, you have the request (like changing your site name) and the token.

At some points, your request needs to pass through some checkpoints, like borders. When you have an expired or non-existing token, the journey is over and you'll get an error.

**[developer version]**

Everytime the User is going to change something on the site (that includes: Changing site name, footer text, status, incidents, logins, changing settings), the Request is given an unique 32-bit character sequence will be given to the Request.
At some point, the request get's validated and needs to pass a Checkpoint (we also call it a "duckman"). At this point the token will be validated with all known tokens from the DataBase. If validated successfully, the code proceeds.

If the token does not exist and the requests policies are set to advanced, the Users account may get logged out as a security measure. Also every token that violates the requests policy will get blacklisted as a known fake-token and the already existing token may change.

Currently DuckStat-OSS will be using one token for all requests.

## Settings

This major update also includes lots of customization!

So here's a list for what you can change now:

- Footer Text
- Site's Name
- Security Level (Normal | Advanced)
- Requests Policy
- Token Policy

Well, it should be clear what the footer text and site name is, but maybe it is not clear what the security level changes or does.

So here's another list :D

### Security Level (Normal | Advanced)

**Normal**

In this Level, the following measures are enabled

- passwords are encrypted
- wrong login attempts disable login for 1 minute
- no sensitive files can be viewed publicly

**Advanced**

- everything from "Normal"
- passwords are hashed
- tokens are going to be used
- tokens and requests policy is strict

### Requests Policy

For what a policy you may ask.

Well, everytime you are going to change something on the site or going to login or request data, you can decide how this should be handled.
You can enable or disable some areas or functions, so you can minimize the loading time your the scripts, when you are (as example) not using the footer function.

You can choose between the following policies:

- `requests_strict` - Requests can only proceed with a token that it got assigned.
- `requests_normal` - Requests can proceed with any valid token.
- `requests_abort` -  Requests are aborted.
- `requests_allow_all` - This is for testing purposes only. Requests can proceed without any token.

We suggest you using `requests_normal`, because it it is quite more lightweight and the requests proceed faster.

### Tokens Policy
**[DELAY: v1.2.5.0]**

Tokens also need a policy to run on.

The tokens are used to authenticate a request with the server.
Tokens are like the passports for your requests. Without them the requests cannot proceed (it also depends on which Request Policy you have activated.)

You can choose between the following policies:

- `tokens_strict` - The request can only proceed, when the token was never used before and it is valid.
- `tokens_normal` - The token sticks to the Request Policy.
- `tokens_blacklisted` - After use, the token get's blacklisted and cannot be used anymore.

**Attention: The tokens policy may change during the development stage**


## Installation Guide

The first time you are downloading DuckStat-OSS you are starting with a guide.

It is asking you for the DataBase Connection, the Site Settings and several policies.

# End