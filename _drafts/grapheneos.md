---
layout: post
title: Fuck your bloatware, I'm off to GrapheneOS
lang: en
tags: grapheneos android mobile google
---

Pardon my language, but I am fed up with this bullshit, and I refuse to
entertain it any longer. In the past, I used the lowest of the low-tier phones
and had zero expectations of them. Once they needed replacing, I did just
that. But in the hope of not having to buy a new phone every year, I decided to
pay extra, so I currently daily-drive a [Google Pixel 8a][pixel-8a], which was
released only two years ago as an upper-mid-range device. You are telling me
that the hardware is so shit now that it cannot reasonably run an up-to-date
Android and I should just buy a new phone again? Fuck you.


## Motivation

As of today, I exclusively run [GrapheneOS][grapheneos] on my phone, and I want
to share my experience so far. But first, I think it is important to explain why
I switched, because that will be a major factor in whether you can relate to my
situation or not.

I am not a hacker, spy, or any kind of person of interest. It's heresy to say
this, but I don't really care about the [security hardening][hardening],
[sandboxing][sandboxing], [automatic reboots][auto-reboot],
[duress PIN][duress-pin], or the sentiment that GrapheneOS is probably the only
mobile phone OS that government agencies can't hack. It's all cool, but not the
reason why I switched. The only thing I really want is having a say in what
software is running on my device.

When I bought my [Pixel 8a][pixel-8a] two years ago, its UX was amazing,
applications launched immediatelly, the UI was smooth, battery life was great,
and in general, I could rely on my phone. But with every _"System update
available"_, _"See what’s new"_, and _"Discover new features"_ notification,
the system got progressively worse and worse, while amazingly, not a single
useful feature was added. Good job, Google. The current state of affairs is that
everything stutters (including the on-screen keyboard, for example),
applications are unresponsive, the system randomly freezes for 10+ seconds,
etc. And the most egregious of them all - I need to travel everywhere with a
power bank because at random times, the phone starts burning in my pocket and
drains the full battery in an hour (while, of course, the app switcher doesn't
show any running application that I could terminate). I suspect some _amazingly
useful_ [AI feature][pixel-ai-features] running in the background.

I would love to run Linux on my phone, but unfortunately, it's far from being a
reliable alternative. Hence, [GrapheneOS][grapheneos].


## Dry-run

Before migrating my primary phone, I dug up my old [Pixel 4a][pixel-4a] to do
some testing. It is a 6-year-old device which is already end-of-life and not
supported anymore. Despite this fact, I was able to install GrapheneOS and all
the applications that I use daily. I kid you not, even though it has objectively
worse hardware, the phone was more responsive and nicer to use than my primary
[Pixel 8a][pixel-8a].

<div class="text-center ">
  <a href="/files/img/geekbench-pixel-8a-vs-4a.png">
    <img src="/files/img/geekbench-pixel-8a-vs-4a.png" alt="Pixel 8a vs Pixel 4a" />
  </a>
  <p>
    <a href="https://browser.geekbench.com/v6/cpu/compare/19549696?baseline=19549815">
      Geekbench CPU comparison of Pixel 8a and Pixel 4a.
    </a>
  </p>
</div>


## Installation

TODO the installation process


## What works

You'll be happy to hear that almost everything works as expected without having
to put in any effort.


### Core phone features

Sadly, when it comes to alternative operating systems for mobile phones,
[making a phone call is not a given][volte]. I am happy to report that
everything works fine on GrapheneOS.

- [Phone calls?][phone]
- [SMS?][sms]
- [Camera][camera]
- Biometrics?


### Google

I would like to de-Google my life eventually, but this was not a priority, and I
am successfully using these.

- [Google Play Store][play-store]
- [Google Calendar][google-calendar]
- [Google Maps][google-maps]
- [Google Authenticator][google-auth]
- [Gmail][gmail]


### Everything else

According to online discussions, banking software is a blocker for many
people, so make sure to research your exact situation. I live in the Czech
Republic and bank with Česká spořitelna, which seems to work perfectly.

- [Netflix][netflix]
- [Spotify][spotify]
- [Jellyfin?][jellyfin]
- [Reddit][reddit]
- [Instagram][instagram]
- [Mastodon][mastodon]
- [George][george]
- [Beeper][beeper]
- [WhatsApp?][whatsapp]
- [Telegram][telegram]
- [Mapy.cz][mapy]
- [Bitwarden][bitwarden]
- [NextCloud?][nextcloud]
- [ChatGPT?][chatgpt]
- [Tailscale][tailscale]
- [Ente Auth][ente]

This is close to being an exhaustive list of all the applications that I use on
my phone.


## What doesn't work

Fortunately, not that many things are causing problems.


## Google Wallet

Google [blocks][google-wallet-issue] its [Wallet][google-wallet] application for
all operating systems that are not certified (read
[don't have a contractual agreement with Google][google-certified]).

Currently the only real alternative is [Curve Pay][curve]. It works fine, which
I am grateful for, but inexplicably, I don't like it that much and am keeping an
eye out for [Walt][walt].


My original understanding was that not only does [Google Wallet][google-wallet]
not work, but also that NFC payments in general don't work either. This turns
out not to be true, or at least not in the Czech Republic. It is possible that
Curve blocks the tap-to-pay functionality for regions outside the EU, but it
seems to work fine here.

Either way, I jumped the gun and ordered [a TAPSTER ring][ring] to pay without
needing my phone (or the actual VISA card).

TODO experience

If Curve NFC payments don't work for you, this or [Garmin Pay][garmin-pay] is a
reasonable workaround.


### Strava

[Strava][strava] deliberately [bans GrapheneOS][strava-ban]. Unless
this changes, there is a zero chance it will work, so don't get your hopes
up. There are open-source alternatives to Strava like [OpenTracks][opentracks]
or [FitoTrack][fitotrack], so you can either switch to them or have a second
device just for Strava.

As far as I know, some smartwatches can run Strava on their own, so my plan is
to do a further research and buy the most affordable option. I hate wearing
watches, so my usage will be limited exclusively to running.

I will update the article once I buy something and have a real-life experience.


## See also

A blog post
[GrapheneOS: Android pro lehce paranoidní uživatele][sesivany-blogpost] (in
Czech) from [Jiří Eischmann][jiri-eischmann] and the
[GrapheneOS Install Guide - Google Pixel - De-Google that device!][youtube-install]
from [Filthy Casual Tech][filthy-casual] were instrumental for me. Thank you
both so much for giving me enough courage to do this.



[google-auth]: https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2
[google-wallet]: https://play.google.com/store/apps/details?id=com.google.android.apps.walletnfcrel
[google-wallet-issue]: https://github.com/GrapheneOS/os-issue-tracker/issues/1506
[sandboxing]: https://grapheneos.org/features#improved-sandboxing
[auto-reboot]: https://grapheneos.org/features#auto-reboot
[duress-pin]: https://grapheneos.org/features#duress
[hardening]: https://grapheneos.org/features#exploit-mitigations
[pixel-benchmarks]: https://nanoreview.net/en/phone-compare/google-pixel-8a-vs-google-pixel-4a#benchmarks
[play-store]: https://play.google.com/store/apps
[google-calendar]: https://play.google.com/store/apps/details?id=com.google.android.calendar
[google-maps]: https://play.google.com/store/apps/details?id=com.google.android.apps.maps
[reddit]: https://play.google.com/store/apps/details?id=com.reddit.frontpage
[instagram]: https://play.google.com/store/apps/details?id=com.instagram.android
[mastodon]: https://play.google.com/store/apps/details?id=org.joinmastodon.android
[netflix]: https://play.google.com/store/apps/details?id=com.netflix.mediaclient
[spotify]: https://play.google.com/store/apps/details?id=com.spotify.music
[mapy]: https://play.google.com/store/apps/details?id=cz.seznam.mapy
[telegram]: https://play.google.com/store/apps/details?id=org.telegram.messenger
[george]: https://play.google.com/store/apps/details?id=cz.csas.georgego
[bitwarden]: https://play.google.com/store/apps/details?id=com.x8bit.bitwarden
[jellyfin]: https://play.google.com/store/apps/details?id=org.jellyfin.mobile
[camera]: https://play.google.com/store/apps/details?id=app.grapheneos.camera.play
[phone]: https://github.com/GrapheneOS/platform_packages_apps_Dialer
[sms]: https://github.com/GrapheneOS/Messaging
[whatsapp]: https://play.google.com/store/apps/details?id=com.whatsapp
[beeper]: https://play.google.com/store/apps/details?id=com.beeper.android
[gmail]: https://play.google.com/store/apps/details?id=com.google.android.gm
[strava-ban]: https://grapheneos.org/articles/attestation-compatibility-guide#apps-banning-grapheneos
[opentracks]: https://play.google.com/store/apps/details?id=de.dennisguse.opentracks.playstore
[fitotrack]: https://play.google.com/store/apps/details?id=de.tadris.fitness
[google-certified]: https://discuss.grapheneos.org/d/36970-play-protect-says-device-is-not-certified-on-pixel-9a/3
[walt]: https://play.google.com/store/apps/details?id=is.walt.app
[curve]: https://play.google.com/store/apps/details?id=com.imaginecurve.curve.prd
[garmin-pay]: https://play.google.com/store/apps/details?id=com.garmin.android.apps.connectmobile
[ring]: https://gotapster.com/products/ceramic-rings-thin?variant=54537301754180
[strava]: https://play.google.com/store/apps/details?id=com.strava
[ente]: https://play.google.com/store/apps/details?id=io.ente.auth
[nextcloud]: https://play.google.com/store/apps/details?id=com.nextcloud.client
[jiri-eischmann]: https://eischmann.cz/
[sesivany-blogpost]: https://blog.eischmann.cz/2025/03/07/grapheneos-android-pro-lehce-paranoidni-uzivatele/
[youtube-install]: https://www.youtube.com/watch?v=PVXmNiSAyFc
[filthy-casual]: https://www.youtube.com/@FilthyCasualTech
[chatgpt]: https://play.google.com/store/apps/details?id=com.openai.chatgpt
[tailscale]: https://play.google.com/store/apps/details?id=com.tailscale.ipn
[pixel-8a]: https://www.alza.cz/google-pixel-8a
[pixel-4a]: https://www.alza.cz/google-pixel-4a-cerna-d6123096.htm
[grapheneos]: https://grapheneos.org/
[pixel-ai-features]: https://store.google.com/au/magazine/introducing-pixel-8a
[volte]: https://computingforgeeks.com/best-linux-phone/
