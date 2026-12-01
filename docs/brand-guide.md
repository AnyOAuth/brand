# AnyOAuth brand guide

Version 1.0 · December 2026 · Questions: hello@anyoauth.com

## What AnyOAuth is

AnyOAuth is sign-in infrastructure for people who build with coding agents. One AnyOAuth
account covers every app you build: your agent creates or reuses the project, registers the
callback, and writes the login code. You do not register a provider OAuth app, copy a
provider callback URL, or manage a provider client secret for each project.

Primary tagline: **One account. All your apps.**
Website headline: **Zero setup. Every app you build.**
Supporting line: **Your agent adds Google, GitHub, and email sign-in in one prompt.**

## Name

Always write **AnyOAuth**: capital A, capital O, no space.

| Use | Do not use |
| --- | --- |
| AnyOAuth | Any OAuth, Anyoauth, AnyOauth, any oauth |
| anyoauth.com | AnyOAuth.com in body copy |
| `@anyoauth` packages, `AnyOAuth/anyoauth` on GitHub | “Any Auth” |

“AnyOAuth” is the product. In a sentence, use “an AnyOAuth account”, “the AnyOAuth
dashboard”, “AnyOAuth sign-in”.

## Boilerplate

**One line (13 words)**
> One account adds Google, GitHub, and email sign-in to every app you build.

**Short (32 words)**
> AnyOAuth adds Google, GitHub, and passwordless email sign-in to every app you build from
> one account — no provider apps, callback URLs, or provider client secrets to manage.

**Standard (66 words)**
> AnyOAuth is sign-in infrastructure for people who build with AI agents. One account covers
> unlimited apps: your coding agent creates the project, registers the callback, and writes
> the login code. Users choose a familiar account, and your app receives a verified profile.
> No provider OAuth app, callback URL, or provider secret to set up for each project. Your app
> still owns its sessions and user records.

**Long (110 words)**
> AnyOAuth is sign-in infrastructure for people who build with AI agents. Instead of
> registering an OAuth app with every provider for every project, you keep one AnyOAuth
> account. Your agent connects the AnyOAuth skill and MCP server, then adds Google, GitHub,
> or passwordless email sign-in to the app you are building. AnyOAuth manages the provider
> applications and the callback; your backend keeps the AnyOAuth client secret and your app
> keeps its own sessions and user records. The profile token is AnyOAuth-issued and scoped to
> profile access. Provider tokens are not returned to your app. Start free with 5,000 logins a
> month and unlimited apps.

## Logo

The mark is a fingerprint that resolves into a person: three arches and a separate hollow
dot. The wordmark is Geist Semibold with tight tracking.

| Asset | Use |
| --- | --- |
| `anyoauth-logo.svg` / `anyoauth-logo-1200.png` | Primary lockup on white or light backgrounds |
| `anyoauth-logo-reverse.svg` | Dark backgrounds (`#030527` or darker) |
| `anyoauth-logo-ink.svg` | Single-ink print, embossing, fax-safe documents |
| `anyoauth-logo-white.svg` | Single-white knockout on photography or color |
| `anyoauth-mark.svg` | Icon-only use where the name is already visible |
| `anyoauth-icon.svg` | White app tile, favicon, light UI |
| `anyoauth-icon-reverse.svg` | Purple app tile, avatars, dark UI |

**Clear space:** at least the height of the dot (about one eighth of the mark height) on all
sides. Keep other logos, text, and video overlays outside that space.

**Minimum size:** 120 px wide for the horizontal lockup, 24 px for the mark, 32 px for the
app tile.

**Do**

- Use the supplied SVG or PNG files.
- Put the primary lockup on white or very light backgrounds.
- Use the reverse lockup on dark backgrounds.
- Scale proportionally.

**Do not**

- Recolor the mark or wordmark outside the supplied variants.
- Stretch, squeeze, rotate, outline, add shadows, glows, or gradients.
- Rearrange the mark and wordmark, or set the name in another typeface.
- Place the ink lockup on a dark or busy background.
- Add a tagline inside the lockup. Keep taglines as separate text.

## Color

| Token | Hex | Use |
| --- | --- | --- |
| Primary | `#6363F1` | Mark, primary buttons, links on white |
| Primary deep | `#5757DF` | Button gradient end, hover |
| Ink | `#29363D` | Wordmark on light, headings |
| Body muted | `#656B8A` | Secondary text |
| Surface tint | `#F4F4FA` | Cards, panels |
| Border | `#E8EAED` | Dividers, card outlines |
| Accent soft | `#F0EFFF` | Badges, selected states |
| Dark background | `#030527` | Dark sections, reverse lockup |
| Dark primary | `#B6AAFF` | Mark and links on dark |

The brand gradient runs `#8A5BDC → #6B62DC → #5A6BE0 → #3687B7 → #6069E8`. Use it for
headline emphasis only, never behind body text.

## Type

- **Geist** for headings, UI, and body. Headings use weight 500 and tracking between
  `-0.035em` and `-0.055em`.
- **Geist Mono** for code, commands, and API details.
- The wordmark uses Geist at weight 600 with `-0.045em` tracking. Use the supplied artwork,
  not live text.

If Geist is unavailable, use Inter or system-ui. Do not substitute a serif or a rounded
display face.

## Voice

Direct, specific, calm. Explain what is centralized and what stays the customer’s job.
Credit the reader’s time; skip superlatives.

**Say**

- “one account, unlimited apps”
- “your agent writes the login”
- “Google, GitHub, and passwordless email”
- “the providers your plan includes”
- “your app owns its sessions and user records”
- “provider tokens are not returned to your app”

**Do not say**

- “all OAuth providers” without checking what is live. Google and GitHub are implemented on
  every plan. Passwordless email is implemented on Scale, Business, Studio, and Agency.
  Microsoft, Apple, Facebook, Discord, LinkedIn, GitLab, Slack, Twitch, and other adapters are
  planned for Business as they ship; do not present a planned provider as available today.
- “SOC 2 certified”, “GDPR compliant”, “HIPAA compliant”, or any audit/legal status we have
  not published.
- “we make OAuth safe”, “OAuth is broken”, or anything that implies provider security is
  solved by AnyOAuth.
- “no setup at all”. You still install the SDK skill and keep your AnyOAuth secret on your
  backend.
- “free forever” or “unlimited logins”. The Free plan is 5,000 logins a month; paid plans have
  monthly allowances.
- Invented customer counts, revenue, or performance benchmarks.

## Sign-in screen

When showing AnyOAuth in a video, use the real product. Crop out browser chrome and any
terminal history that contains a client secret, API key, email address, or token. If you
recreate the UI for a thumbnail, keep the layout, colors, and wording identical to the
product and label it as an illustration if it is not a capture.

## Attribution

“AnyOAuth” and the fingerprint mark are trademarks of AnyOAuth. You may use the supplied
assets to describe or review AnyOAuth. Do not use them in a way that suggests endorsement of
another product, and do not register a domain, channel, or app name that is confusingly
similar.
