# AnyOAuth wording pack

Approved copy for reviews, tutorials, newsletters, and partner pages. Version 1.0 ·
December 2026.

Use these blocks verbatim, or edit them without adding claims that are not on this page. The
full rules are in `brand-guide.md`.

## Taglines

- **One account. All your apps.**
- **Zero setup. Every app you build.**
- **Your agent adds Google, GitHub, and email sign-in in one prompt.**

## Descriptions

**13 words**
> One account adds Google, GitHub, and email sign-in to every app you build.

**32 words**
> AnyOAuth adds Google, GitHub, and passwordless email sign-in to every app you build from one
> account — no provider apps, callback URLs, or provider client secrets to manage.

**66 words**
> AnyOAuth is sign-in infrastructure for people who build with AI agents. One account covers
> unlimited apps: your coding agent creates the project, registers the callback, and writes the
> login code. Users choose a familiar account, and your app receives a verified profile. No
> provider OAuth app, callback URL, or provider secret to set up for each project. Your app still
> owns its sessions and user records.

**110 words**
> AnyOAuth is sign-in infrastructure for people who build with AI agents. Instead of registering
> an OAuth app with every provider for every project, you keep one AnyOAuth account. Your agent
> connects the AnyOAuth skill and MCP server, then adds Google, GitHub, or passwordless email
> sign-in to the app you are building. AnyOAuth manages the provider applications and the
> callback; your backend keeps the AnyOAuth client secret and your app keeps its own sessions and
> user records. The profile token is AnyOAuth-issued and scoped to profile access. Provider tokens
> are not returned to your app. Start free with 5,000 logins a month and unlimited apps.

## Key messages

1. One AnyOAuth account covers unlimited apps. There is no account-per-app.
2. Your coding agent does the integration: it creates or reuses the project, registers the exact
   callback, keeps the secret on the backend, and writes the login.
3. No provider OAuth app, provider callback URL, or provider client secret for each project.
4. Users sign in with Google, GitHub, or a passwordless email link. Your app receives a verified
   profile, not a provider token.
5. Your app owns its sessions, user records, and permissions.
6. Start free: 5,000 logins a month, unlimited apps. No card.

## Product facts

| Question | Answer |
| --- | --- |
| What is it? | Hosted social and passwordless sign-in for apps, built for agent-assisted development. |
| Providers | Google and GitHub are implemented today on every plan. Passwordless email is implemented on Scale and Business (and Studio/Agency lifetime). Other OAuth providers are planned for Business as adapters ship; only name a provider if we confirm it is live. |
| Free plan | $0, 5,000 logins/month, unlimited apps, Google + GitHub. |
| Monthly plans | Pro $19 (100,000 logins), Scale $99 (1,000,000 + passwordless email), Business $399 (10,000,000 + passwordless email; other OAuth providers as adapters ship). |
| AppSumo lifetime | One code $49 Solo · two codes $98 Studio · three codes $147 Agency. 50,000 / 150,000 / 500,000 logins a month. Lifetime tiers include Google, GitHub, and (Studio/Agency) passwordless email — no other OAuth providers. |
| What counts as a login? | One completed project sign-in. Reusing an app session does not count. Dashboard sign-ins are free. |
| Provider passwords? | Never collected or stored by AnyOAuth. |
| Provider tokens? | Used server-side during sign-in; not persisted or returned to the customer app. |
| What does the app receive? | Subject, provider, provider subject, name, username, email, email verification status, avatar. Missing fields are null. |
| Sessions? | The managed Node router can issue encrypted app cookies, or connect your own session store. Your app owns user records. |
| Email support? | Passwordless email only, no passwords. On eligible plans. |
| UI language? | English today. There is no Arabic or RTL interface yet. |
| Get started | `https://app.anyoauth.com` — sign in with Google, GitHub, or email. No card for Free. |

## Claims to avoid

- **“All OAuth providers.”** Only Google, GitHub, and passwordless email are implemented today.
  Microsoft, Apple, Facebook, Discord, LinkedIn, GitLab, Slack, Twitch, and other adapters are
  planned for Business as they ship. Name a provider only after we confirm it is live.
- **“SOC 2 certified”, “GDPR compliant”, “HIPAA compliant”.** No audit report or certification
  is published.
- **“Unlimited logins” or “free forever”.** The Free plan is 5,000 logins a month; paid plans
  have monthly allowances.
- **“No setup at all”.** You still install the skill and keep your AnyOAuth secret on your
  backend.
- **“Arabic support” or “RTL interface”.** The product UI is English today.

## Links

Use the plain links in conversation. Use the tracked link in a video description.

- Product: https://anyoauth.com/
- Create an account: https://app.anyoauth.com
- Documentation: https://anyoauth.com/docs/
- Agent setup: https://anyoauth.com/agents/
- Pricing: https://anyoauth.com/pricing/
- AppSumo redemption: https://anyoauth.com/appsumo/
- Security model: https://anyoauth.com/security/
- Brand and partners: https://anyoauth.com/partners/

Tracked link for this collaboration:

```text
https://anyoauth.com/?utm_source=youtube&utm_medium=video&utm_campaign=partners&utm_content=aeghub
```

## Copy-paste video description

```text
AnyOAuth — حساب واحد. كل تطبيقاتك.
أضف تسجيل الدخول عبر Google وGitHub والبريد الإلكتروني بدون كلمة مرور إلى كل تطبيق تبنيه من
حساب واحد. وكيل البرمجة ينشئ المشروع ويسجّل عنوان إعادة التوجيه ويكتب كود الدخول.

جرّب مجانًا (5,000 عملية دخول شهريًا وتطبيقات غير محدودة):
https://anyoauth.com/?utm_source=youtube&utm_medium=video&utm_campaign=partners&utm_content=aeghub

التوثيق: https://anyoauth.com/docs/
إعداد الوكيل: https://anyoauth.com/agents/
عرض AppSumo: https://anyoauth.com/appsumo/

00:00 المشكلة: OAuth لكل مشروع
01:10 ما هو AnyOAuth
02:30 التسجيل وإعداد الوكيل
04:00 إضافة تسجيل الدخول إلى تطبيق
07:00 تجربة الدخول
08:30 الأسعار والخطة المجانية
09:30 الخلاصة

هذا الفيديو برعاية AnyOAuth. الآراء في الفيديو آراء صانع المحتوى.
```

## Suggested titles

- AnyOAuth: تسجيل الدخول لكل تطبيق من حساب واحد
- أضف تسجيل الدخول إلى أي تطبيق مع وكيل البرمجة | AnyOAuth
- لا مزيد من إعداد OAuth لكل مشروع — AnyOAuth مع Claude Code وCodex
- جربت AnyOAuth: تسجيل الدخول بدون إنشاء تطبيق OAuth لكل مشروع

## Disclosure

Say it once, in the video and in the description:

- English: “This video is sponsored by AnyOAuth.”
- Arabic: “هذا الفيديو برعاية AnyOAuth.”

If you received a free plan, account credit, or payment, disclose it. Use YouTube’s paid
promotion toggle when it applies. Do not present a sponsored review as an independent test.

## Corrections

If a claim in your script is wrong, we will tell you before publication. If a published video
contains a factual error about price, plan limits, providers, or security, tell us and we will
send the exact correction. We do not ask for editorial approval of your opinion.
