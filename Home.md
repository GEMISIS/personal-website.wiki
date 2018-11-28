Welcome to the wiki for my personal website! This wiki covers how you can deploy your own version of this website, customized for you! I have a version of this deployed at my personal website, [https://www.geraldmcalister.com](https://www.geraldmcalister.com).

# About
This is the repository for my personal website. It's designed to be pretty static, so that it can be easily deployed to an AWS S3 bucket, or via [GitHub Pages](https://pages.github.com/). The exception to this is the contact page, which has two options: A static version that reveals your email address **only in the code**, and a dynamic one that requires an AWS Lambda setup to utilize.

**Note that the email provided in the configuration is an anti-spam email! Do not try to send emails to it.**

# Setup
There are two parts to setting up the project: The base setup, and the deployment. First, follow the steps to do the base setup, then select either the [Static Deployment](https://github.com/GEMISIS/personal-website/wiki/Static-Deployment) or the [Dynamic Deployment](https://github.com/GEMISIS/personal-website/wiki/Dynamic-Deployment) depending on which you want.
## Base Setup
You will need to do these steps, no matter which setup type you use!

1. Fork the project for yourself. You can keep the repository private and still deploy it!
2. Modify all of the [JSON configuration files in the config folder](https://github.com/GEMISIS/personal-website/tree/master/configs) to your desired settings. 
3. If you decide to use a purely static site, ensure that you have provided a [valid email for the **user\_email** variable](https://github.com/GEMISIS/personal-website/blob/master/configs/config.json#L3) and have said [whether you are using **formspree\_gold**](https://github.com/GEMISIS/personal-website/blob/master/configs/config.json#L4). Otherwise fill out the dynamic variables.

**Note that if you are using Formspree Gold, you will need to supply a Google Recaptcha key as well!**

After doing the base setup and configuring the project for yourself, you will need to then choose which type of deployment you wish to do:
* [Static Deployment](https://github.com/GEMISIS/personal-website/wiki/Static-Deployment)
* [Dynamic Deployment](https://github.com/GEMISIS/personal-website/wiki/Dynamic-Deployment)

# FAQ
## Who should use this?
Anyone who wants a custom website and doesn't want to deal with the hassle of choosing a design. This website is designed to maximize usability and customization at the same time.
## What kind of security does this provide?
Because the website can be deployed statically, there's not a whole lot of concern on security here. However, there are a lot of iFrames in use for the Projects page, so be wary of where you link to in order to prevent cross-site scripting bugs. Also be aware that if you deploy it 100% statically your email address will be exposed on the source code of the contact page (you can fix this by setting up a Lambda function as described on the Dynamic Deployment Tutorial page).
## How much does this cost to deploy?
It depends on how you deploy it. If you deploy it through [GitHub Pages](https://pages.github.com/), you can in theory do so for 100% free, but you will sacrifice certain things (such as keeping your email address out of the source code). AWS is pretty cheap however, and even with an SSL certificate I am able to keep my current costs in AWS below $1.00 USD per month (ie: You can probably use the free tier for hosting this).
## How much customization can I add?
You can customize the majority of text on any given page, as well as all of the social media icons, links, etc. You can even customize the color scheme by providing your own [Bootstrap Theme](https://pikock.github.io/bootstrap-magic/).
## How much does this cost?
All of this is provided for free as-is. The goal of this was to provide a highly flexible yet simple website design that looks nice and works well that can be deployed cheaply. All I ask is that you keep the link to this project on your page so others can easily find it.
## Do you track any information about my website?
**No!** None of the information you enter into your site is tracked through this, nor do I track where and how it is used! I do provide the ability to add Google Analytics to your website, **but this is for you to use, not me**.
## Is this website mobile friendly?
Yes! The website is designed to work across many web browsers and devices!
## What web browsers does this work in?
So far, the website has been tested and verified in the following web browsers:
* Google Chrome (Windows, Mac, iOS, Android, and Linux)
* Mozilla Firefox (Windows, Mac, Android, Linux)
* Safari (Mac, iOS)
* Microsoft Edge (Windows)
* Internet Explorer 11 (Windows)
**Please note that any custom code that you add is not guaranteed to work in any of these browsers!**