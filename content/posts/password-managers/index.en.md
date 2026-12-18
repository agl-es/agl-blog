---
date: '2026-12-15T14:27:07+01:00'
draft: false
title: 'Password managers'
tags:
    - Basics-Conceptos básicos
    - General
translationKey: password-managers
---
Hello everyone!

Today, we are going to see a small introduction about password managers, the different types in the market and why they are useful defending ourselves from attackers and helping us on an enterprise level.

## Introduction and why I created this post

As a professional that has been in this sector for years, I have seen some security errors related to how we manage confidential information. I'm not talking only about passwords, but credit card info, API tokens, private keys, etc.

A lot of them are stored in a plain text (txt) file, a "protected" word, or simply written up on a paper. Waiting for a 3rd party to easily access them.

That's why I think it's necessary to share the existence of these marvelous programs, not only because it's something that we IT workers use, but because it's a tool that could help us on our daily basis (Since... Who creates a truly random one for each service and remembers it...?) or on a professional level, independent of our sector or job position.

Besides, contrary to what most people think, these programs are truly easy to configure and use on a daily basis.

Before we start, to understand the necessity of password managers, I have to give you some context of the problems associated with passwords and why incidents or attacks related to them happened.

For those of you who aren't that tech-savvy, don't worry, I'll try to explain it in the most simple way possible.

### Problem 1. The Brute Force

The brute force attack base is to try to "guess" a password by trying all the possible combinations.

For example, let's imagine that we have a 4-digit password in a numeric lock. To guess it, first we would try 0001, then 0002... And we would keep going until we hit the correct one.

As you may understand, in that example it would take a while.... But in the computing world, this process is quite fast. We are talking about trying hundreds of combinations per minute with programs like Hydra.

#### How do we fix this problem?

Simple, forcing the attackers to spend too much time trying to guess our password. To the point that it isn't worth it for them. To make it possible, we will generate a long and complex password. With numbers, uppercase, lowercase, special characters, etc...

An example of a long and complex password could be:

ZaxO!+)!0R2.9;v&4"9w)[

This one could take years to be cracked.

`But, a long password is too difficult to remember...`

### Problem 2. Reusing the passwords and repetitive patterns

**We tend to repeat passwords** (or variants of them) in multiple services. If an attacker manages to get access to two of our passwords, it's possible that it can guess our generation process.

And watch out! They *may* get access to one of our passwords without us doing anything. A company may have been hacked in the past and their application databases can be leaked, therefore our password too.

To put an example of repetitive patterns:
- On Facebook I have "jerry-facebook-12" as a password
- On Instagram I have "jerry-instagram-13" as a password.

Therefore, if an attacker gets access to those 2 passwords, it can predict that the eBay one can be perito-ebay-x. X being a number between 0 to 100.

#### How do we fix this problem?

Generating a complex and repetitive pattern-free password for each service.

`But... It's complicated for us to remember them because they aren't simple` (duh)

### Problem 3. The "simple" reminders

Let's imagine that my dog is called Tom and the year I was born was 2001. Then, to always remember my password, I use "Tom2001" as a password.

If an attacker **briefly researches my social networks** using OSINT (Open Source Intelligence) or tries to stalk a little bit in my personal life, it's probable that they will get my password in a trivial manner.

#### How do we fix this problem?
Not including anything of our personal life in the password.

---

Now that we know the problems, let's see how to fix them easily. Use a password manager.

## What's a password manager?

Password managers are software or services that **let us save and generate credentials** (normally passwords) or another type of confidential data in a secure and centralized way.

The passwords that we generate in the manager will be random, and thanks to the manager saving each credential, we can have a different password for each service/web.

We can imagine it as a vault that stores our most precious items (the passwords). And as a vault, we need a password to open it. That would be the master password, that would be the "only one" that we should remember. Since this password protects the other ones, it should be long and complex (and obviously it shouldn't have any of the problems that we said previously).

**So I only need to remember a single password?!**

Well, in my point of view, we should also remember the password of our email (and we shouldn't have it stored in our manager), because in the case that we forget our master password or somebody hijacks our password manager, we could recover the access to our accounts thanks to our email.

## Types of password managers

With this introduction ended, I'm going to give some examples of password managers. We will divide them into two categories:
- *Online*: Those that do require internet access to manage our credentials. We can access them from a link in any device
- *Offline*: Those that do NOT require internet access to manage our credentials. We need to have a file known as a database that will save the information.

**And... Is there anything different apart from the need of internet access?**

Yes, I at least tend to distrust writing really confidential info in the online systems. Since an attacker from the other part of the world can access the web of the manager and, if it has the master password, it can access the other credentials.

On the other hand, with the offline managers, the attacker has to have access to my master password **and my database file**.

### Offline Managers

#### Keepass (And its forks)

![Keepass Example](images/compressed/en/keepass_compressed.webp)

<https://keepass.info/>

*For me, my friends, and people that I have worked with in IT, this program is the best*

It's free, open source, and thanks to the GPL license **we can use it in a professional manner without needing to pay a license**.

The **original** Keepass is only available in Windows, Linux and MacOS. But there are forks based on the same code for Android (Keepass2Android), iOS (Strongbox) and even for Blackberry (KeePassBB).

Additionally, and thanks to being open source, there are *plugins* that complement and give extra functionalities to the original software, such as having better support for SSH keys, synchronizing the database with Drive, etc...

Keepass keeps the credentials in a kdbx file, it lets us select the algorithm for the database encryption, create folders, change the icons and even select a color for the credentials so we can have a better organization.

In the base version, without plugins, we can store:
- Logins
- And additionally, each entry has a notes part. This can be used in multiple ways.

Apart from that, it lets us configure things such as the expiration date of the password or add a TOTP.

### Online Managers

#### Bitwarden

![Bitwarden Example](images/compressed/en/bitwarden_compressed.webp)

<https://bitwarden.com/es-la/>

Bitwarden is a service that has multiple payment plans, one of them is free for personal use with some limitations, another one is a premium personal one, another one for families and lastly, one for companies.

The main advantage of Bitwarden is the **chance of self-hosting it**, giving us the opportunity to have more privacy or control (for example, only letting access with a local VPN).

In the free plan, it lets us store:
- Logins.
- Credit/Debit cards.
- User identities.
- SSH keys.
- Cipher notes.

It also lets us save the credentials in folders.

As an advantage vs the other managers, it offers us the possibility of forcing us to introduce the master password when we want to access one of its entries.

Thanks to everything that I said, this is my personal favorite online manager and the one that I have used in less "critical" activities. For example, to store the credentials of my class projects.

#### LastPass

![Lastpass Example](images/compressed/en/lastpass_compressed.webp)

<https://www.lastpass.com/es>

LastPass is one of the pioneering services in this area.

This service is similar to Bitwarden, it has a freemium model where we can get an account completely for free but, some functions won't be accessible.

The most important limitation is that we would only be able to access from 1 device, it won't let us share the passwords with other people and will limit the size of the files that we can upload. But for me, since it's a password manager for personal use, it's not a big deal and I don't think those limitations are too much.

On the other hand, I have to say that it has a better visual interface compared to Bitwarden.

The types of information that we can save are:
- Logins (That we can share with other users).
- SSH keys.
- Debit/Credit cards.
- Addresses.
- Bank accounts.
- Cipher notes

It also lets us save the credentials in folders.

Personally, I started using this manager, but with the passage of time and since it got hacked once, I stopped using it for my projects.

## Some considerations/tips
1. When you create the master password, be sure that it's complex. Use numbers, uppercase, lowercase, special characters and make it long (if possible more than 20 characters).
2. Increase the iterations. In some managers like Keepass you can change the number of iterations for the decryption. This means a longer time when we open the database. But it gives the advantage of making the attackers take more time in a brute force attack.
3. If the webpage or service that you are configuring the credentials for asks you for recovery questions, you can generate random strings as answers and save them in the notes part of that entry.
4. If you are using multiple authentication factors (2FA, MFA), it will generate some backup codes. You can also save them in the notes part. But it's safer if you store them in another database file.
5. A lot of managers have the possibility of importing/exporting entries or groups. This can be useful to migrate info from one manager to another one. For example, if you have an Excel spreadsheet with the passwords, you can import them to the manager if you save them into a CSV first.
6. A password manager does not replace the double authentication factor. You should use it if possible with a mobile phone instead of using the manager.
7. If a credential leak happens, some online managers give a warning. But you can always use websites like <https://haveibeenpwned.com/> to verify if they have leaked your password.
8. At some point you can forget the master password. Save a copy of it in a safe place, like a safe/vault.
---
`The password managers are the first and simplest step to get better security.`