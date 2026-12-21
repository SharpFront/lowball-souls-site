# Lowball Souls site (GitHub Pages)

`privacy/index.html` is the public privacy policy (English and Russian).

Before publishing, replace every highlighted placeholder in it:
- `[developer name]` / `[имя разработчика]`
- `[contact e-mail]` / `[адрес электронной почты]`
- `[EU / US]` / `[ЕС / США]` - the data region chosen when creating the Sentry organization

Publish: create a public GitHub repository (for example `lowball-souls-site`), put the contents of this
folder at its root, then Settings -> Pages -> Deploy from branch `main`, folder `/ (root)`.
The policy is then at `https://<user>.github.io/lowball-souls-site/privacy/`.

Put that address into `Config/DefaultGame.ini`, section `[PawnShop.Privacy]`, key `PrivacyPolicyUrl` (in quotes: `PrivacyPolicyUrl="https://..."`),
and into Steamworks (store page -> privacy policy).
