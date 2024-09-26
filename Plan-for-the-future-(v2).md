# 🧊 Dissonity version 2 plan 🧊

Even though version 2 is (mostly) functional, there's still lots of things to do:

- Testing every feature
- Branding (mainly the logo)
- Writing user-friendly documentation for the final release
- Adding or removing certain features
- Repository stuff (READMEs, licenses, contribution guidelines...)
- If the developer-preview ends soon, implementing the new features ([it literally ended](https://discord.com/developers/docs/change-log#activities-general-availability) as I typed it, oh my... 😭)

<br>

**There's no ETA** for when version 2 should be ready for production, we'll take our time to make it good.

---

For now, this is everything that could change soon:

## [Mock limitations](https://github.com/Furnyr/Dissonity/wiki/Mock#considering)

## Api.User and Api.GuildMember properties

If the developer is using the `identify` and/or `guilds.members.read` [OAuth2 scopes](https://discord.com/developers/docs/topics/oauth2#shared-resources-oauth2-scopes), Dissonity could (optionally) automatically subscribe to `CurrentUserUpdate` and/or `CurrentGuildMemberUpdate` events and allow them to access the up-to-date objects through these properties.

This change would required the concept of "internal subscription", since even if the developer removes all of their listeners, the subscription to these events should never be removed.

## Unit testing?

Maybe adding some kind of tests would be a good idea in the long run. I'm open for feedback.

## Pure web build

I'm considering how to support web-only activities too.

<br>

## ⚒️ Known issues ⚒️

I'm aware that there's issues with the screen resizing or going black, I'm still researching this.
