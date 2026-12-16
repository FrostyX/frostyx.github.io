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

Since last week, I have been exclusively running [GrapheneOS][grapheneos] on my
phone, and I want to share my experience with it so far. But first, I think it
is important to explain why I switched, because that will be a major factor in
whether you can relate to my situation or not.

I am not a hacker, spy, or any kind of person of interest. It's heresy to say
this, but I don't really care about [security hardening][hardening],
[sandboxing][sandboxing], [automatic reboots][auto-reboot],
[duress PIN][duress-pin], or the sentiment that GrapheneOS is probably the only
mobile phone OS that government agencies can't hack. It's all cool, but not the
reason why I switched. The only thing I really want is to have a say in what
software is running on my device.

When I bought my [Pixel 8a][pixel-8a] two years ago, its UX was amazing,
applications launched immediatelly, the UI was smooth, battery life was great,
and in general, I could safely rely on my phone. But with every _"System update
available"_, _"See what’s new"_, and _"Discover new features"_ notification, the
system got progressively worse and worse, while amazingly, not a single useful
feature was added. Good job, Google. The state of affairs just before I
switched was that everything stuttered (including the on-screen keyboard, for
example), applications were unresponsive, the system would randomly freeze for
10+ seconds, etc. And the most egregious of them all - I needed to travel
everywhere with a power bank because at random times, the phone started burning
in my pocket and drained the full battery in an hour (while, of course, the app
switcher didn't show any running application that I could terminate). I suspect
some _amazingly useful_ [AI feature][pixel-ai-features] running in the
background.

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

I am not a phone nerd. I don't like to tinker with my phone, I don't want to
experiment with it, and I don't want to push the limits of what is possible. I
just want to use it. Back in the day, I had to install a custom ROM on my
beloved [HTC Desire Z][htc] out of necessity, and I am still traumatized by
the fear of bricking it. From what I remember, the installation process was much
more sketchy in 2012 than it is today. Saying it's easy now would be a big
understatement.

I intentionally don't want to describe the full installation instructions
here. But basically, you connect the phone via USB, go to the official
[Web installer][web-installer] page, and click buttons like "Unlock bootloader",
"Download release", "Flash release", and "Lock bootloader". The whole process
takes 5 minutes, and then you are done.

Let me just note that the website didn't work for me in the [Zen browser][zen]
because  apparently it doesn't support WebUSB. This was easily workarounded by
using Chromium.

When doing my dry-run installation on [Pixel 4a][pixel-4a], I had to
follow the [CLI install guide][cli-install] because the device is end-of-life,
so I needed to manually find the latest GrapheneOS image that still supported
it.


## What works

You'll be happy to hear that almost everything works as expected without having
to put in any effort.


### Core phone features

Sadly, when it comes to alternative operating systems for mobile phones,
[making a phone call is not a given][volte]. I am happy to report that
everything works fine on GrapheneOS.

- [Camera][camera]
- [Phone calls][phone]
- [SMS][sms]
- Biometrics


### Google

I would like to de-Google my life eventually, but this was not a priority, and I
am successfully using these.

- [Google Play Store][play-store]
- [Google Authenticator][google-auth]
- [Google Calendar][google-calendar]
- [Google Photos][google-photos]
- [Google Maps][google-maps]
- [Gmail][gmail]


### Czech

According to online discussions, banking software is a blocker for many
people, so make sure to research your exact situation. I live in the Czech
Republic and bank with Česká spořitelna, which seems to work perfectly.

- [George][george]
- [IDOS][idos] - Can't be installed via Google Play Store,
  use [Aurora Store][aurora-store] instead
- [Mapy.cz][mapy]
- [Foodora][foodora]
- I didn't test [eDoklady][edoklady] yet


### Everything else

- [Airbnb][airbnb]
- [Beeper][beeper]
- [Bitwarden][bitwarden]
- [ChatGPT][chatgpt]
- [Ente Auth][ente]
- [GitHub][github]
- [Hue][hue]
- [Instagram][instagram]
- [Jellyfin][jellyfin]
- [Marshall Bluetooth][marshall]
- [Mastodon][mastodon]
- [Netflix][netflix]
- [NextCloud][nextcloud]
- [Reddit][reddit]
- [Spotify][spotify]
- [Tailscale][tailscale]
- [Telegram][telegram]
- [UGREEN NAS][ugreen-nas]
- [WhatsApp][whatsapp]

This is close to being an exhaustive list of all the applications that I use on
my phone.


## What doesn't work

Fortunately, not that many things are causing problems.


## Google Wallet

Google [blocks][google-wallet-issue] its [Wallet][google-wallet] application for
all operating systems that are not certified (read
[don't have a contractual agreement with Google][google-certified]).

Currently, the only real alternative is [Curve Pay][curve]. It works fine, which
I am grateful for, but inexplicably, I don't like it that much, and am keeping an
eye out for [Walt][walt].

According to online discussions, NFC payments seem to work for some people, but
they don't work for me. My card is in [Curve Pay][curve], I can double-press the
power button to open the wallet, but when touching it against a terminal, it
does nothing. I am still not sure if this is a mistake on my side, a missing
feature in GrapheneOS, or a regional problem (Czech Republic with a VISA from
Česká spořitelna).

Either way, I worked around this limitation by ordering a [TAPSTER ring][ring]
to pay without needing my phone at all (or without needing the actual VISA
card). It works perfectly, except for the fact that I am too stupid to measure
my fingers properly. Another alternative may be [Garmin Pay][garmin-pay] if you
like wearing watches.


### Strava

[Strava][strava] deliberately [bans GrapheneOS][strava-ban]. Unless
this changes, there is zero chance it will work, so don't get your hopes
up. There are open-source alternatives to Strava like [OpenTracks][opentracks]
or [FitoTrack][fitotrack], so you can either switch to them or have a second
device just for Strava.

As far as I know, some smartwatches can run Strava on their own, so my plan is
to do a further research and buy the most affordable option. I hate wearing
watches, so my usage will be limited exclusively to running.

I will update the article once I buy something and have a real-life experience.


## See also

The blog post
[GrapheneOS: Android pro lehce paranoidní uživatele][sesivany-blogpost] (in
Czech) from [Jiří Eischmann][jiri-eischmann] and the
[GrapheneOS Install Guide - Google Pixel - De-Google that device!][youtube-install]
from [Filthy Casual Tech][filthy-casual] were instrumental for me. Thank you
both so much for giving me enough courage to switch.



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
[camera]: https://play.google.com/store/apps/details?id=com.google.android.GoogleCamera
[phone]: https://play.google.com/store/apps/details?id=com.google.android.dialer
[sms]: https://play.google.com/store/apps/details?id=com.google.android.apps.messaging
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
[htc]: https://mobilni-telefony.heureka.cz/htc-desire-z
[web-installer]: https://grapheneos.org/install/web
[cli-install]: https://grapheneos.org/install/cli
[zen]: https://zen-browser.app/
[idos]: https://play.google.com/store/apps/details?id=cz.mafra.jizdnirady
[hue]: https://play.google.com/store/apps/details?id=com.philips.lighting.hue2
[github]: https://play.google.com/store/apps/details?id=com.github.android
[aurora-store]: https://f-droid.org/packages/com.aurora.store/
[edoklady]: https://play.google.com/store/apps/details?id=cz.gov.edoklady
[foodora]: https://play.google.com/store/apps/details?id=cz.ulikeit.damejidlo
[ugreen-nas]: https://play.google.com/store/apps/details?id=com.ugreen.pro
[airbnb]: https://play.google.com/store/apps/details?id=com.airbnb.android
[google-photos]: https://play.google.com/store/search?q=google%20photos
[marshall]: https://play.google.com/store/apps/details?id=com.zoundindustries.marshallbt
