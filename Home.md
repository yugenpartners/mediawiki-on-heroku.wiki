This repository and its wiki provide step-by-step instructions for deploying MediaWiki on Heroku in configurations we have found useful:

1. [Basic installation](/yugenpartners/mediawiki-on-heroku/wiki/1-Basic-Installation)
2. [With file uploads](/yugenpartners/mediawiki-on-heroku/wiki/2-File-Uploads)
3. [With shared users](/yugenpartners/mediawiki-on-heroku/wiki/3-Shared-Users)

# Problem statement: or, why run MediaWiki at Heroku?

**Tl;dr:**  How to make MediaWiki twelve-factor-ish, specifically for deployment at Heroku.

On the one hand, MediaWiki can be considered the canonical wiki platform: popular, proven, and immediately recognizable everywhere as how a wiki should look and act.  For this reason, for [our wiki project](https://www.yugenpedia.org) we felt we would need a good reason to use anything *other* than MediaWiki.

On the other hand, as the MediaWiki team [concedes](https://www.mediawiki.org/wiki/Manual:What_is_MediaWiki%3F):

> MediaWiki is geared towards the needs of the Wikimedia projects.
> 
> The program was primarily developed to run on a large server farm for Wikipedia and its sister projects. Features, performance, configurability, ease-of-use, etc are often designed in this light; if your needs are radically different the software might not be appropriate for you.

Because of MediaWiki's own evolution [since 2001](https://www.mediawiki.org/wiki/MediaWiki_history), it runs best on Wikimedia's specialized, well-tooled infrastructure and plausibly on [shared Web hosting](https://en.wikipedia.org/wiki/Shared_web_hosting_service).

**What about everyone in the middle?**  We don't want to deal with the limitations of shared hosting nor (for the most part) muck around with servers, so we run our applications at Heroku.  Heroku, as well as container-oriented approaches more generally, enforces the so-called ["twelve-factor"](https://en.wikipedia.org/wiki/Twelve-Factor_App_methodology) paradigm.

Alas, MediaWiki does not comply with the twelve-factor paradigm.  This project explains how to bridge the gap.


# Acknowledgments

[Casey Watts](https://github.com/caseywatts) left the [breadcrumbs](https://gist.github.com/caseywatts/d04bda6626ef2c6c8f97) we followed in this implementation.
