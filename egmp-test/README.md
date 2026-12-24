# egmp-test: can egmp-bluelink sign in fresh?

This is **not Niro Direct**. It's [egmp-bluelink](https://github.com/andyfase/egmp-bluelink-scriptable) v1.15.1 by Andy Fase ([MIT](LICENSE)), an unchanged copy of the release build, under the name `egmp-test` so it gets its own saved settings. It's here to check whether that app can sign in to Kia Europe today.

## Before you run it
- It asks for your Kia email, password and PIN, and it can send commands to your car. You don't need to send any.
- It's someone else's code. It hasn't been audited here.
- It doesn't check server security certificates ([their issue 130](https://github.com/andyfase/egmp-bluelink-scriptable/issues/130)). Don't use it on public Wi-Fi.
- If you already use egmp-bluelink, **don't reset, rename or delete your own script**. A new sign-in might end your existing session. If you can't risk that, skip this test.

## Steps
1. Download [egmp-test.scriptable](https://github.com/bobdallama/niro-direct-eu/raw/main/egmp-test/egmp-test.scriptable), then in Files tap it, or share it to Scriptable.
2. Run **egmp-test**.
3. If it asks for your login, enter it **once**. Say whether it shows your car. If it fails, don't keep retrying.
4. If it opens already showing your car, close it and say so. It picked up an older saved login, so the test doesn't count.
