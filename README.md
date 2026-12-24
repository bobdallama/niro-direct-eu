# Niro Direct for Europe

An early, in-development version of [Niro Direct](https://github.com/bobdallama/niro-direct) for Kia Niro EV owners in **Europe and the UK**. The US version is a free, unofficial iPhone app and widgets built with Scriptable.

**This is not a finished app yet.** Kia's European service works differently from the US one, so the sign-in is being worked out first. There is only a test here for now.

Sign-in uses your Kia email and password, typed into the script on your own phone. The password is encrypted on the phone before it's sent and goes only to Kia; it is never shown or stored anywhere but this phone's Keychain.

This is unofficial and not connected with Kia. Kia can change or block its service at any time, and use is at your own risk. See [CREDITS](CREDITS.md).

## Testing
- [status-check](status-check) — signs in to Kia Connect, shows what your car reports, and can test a command (lock, unlock, climate, charge). Reading is free; a command only runs if you choose one and enter your Kia PIN.

## What works so far
- Signing in with your Kia email and password, encrypted on your phone and sent only to Kia.
- Reading the car's status.
- Commands (lock, unlock, climate, charge) — being tested now.

## Not done yet
- The full app and widgets.
- Keeping you signed in, so you don't sign in often.
