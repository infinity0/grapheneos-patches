# Patches for root on production builds

## Background

Common Android terminology around root power is overloaded and confusing. Things like Magisk/KernelSU/APatch etc go beyond normal UNIX root power, by providing a user facing API (and UI) that allows the human user to delegate this root power (including a "su" binary) to applications. To avoid confusion, we'll call this "root+api" instead of simply "root" in our documentation here. This is **indeed** a moderately-significant security risk, since the base AOSP system previously did not have this API nor the ability to delegate root power.

Actually, the base AOSP system does *already provide* root power (including a "su" binary) in certain build modes, namely `userdebug` and `eng`. Unlike root+api, this *cannot* be accessed by applications, but only by a human user via restricted channels - specifically, via adb and trusted system shells, over a trusted USB client, and not the screen UI. [^1] For example, ConnectBot's "local shell" *cannot* access this su, even if it is installed. Since the `userdebug` build mode is an official mode meant not only for testing with fake data but also *real live production user data*, AOSP (and GrapheneOS) evidently deems these channels **secure enough** for these *real* purposes.

## Functionality

This patch enables root power via these restricted channels, in the `user` (production) build mode as well. All the security controls used by these channels are retained: root power can only be accessed by a human user via e.g. adb, and not by applications. It is therefore **as secure as** the officially-supported `userdebug` build mode. (Other tools and features that are included in `userdebug` but excluded from `user`, continue to be excluded.)

## Purpose

This root power is useful for performing high-level device administration tasks e.g. simple and convenient full backups of a multi-user system, data transfers between user profiles, etc, [^2] that the normal Android application security model has not addressed adequately. It *cannot* be used to give root power to an app that needs this e.g. some open source system tools.

Having this root power be available on the `user` build mode, as opposed to simply using `userdebug` directly, helps to avoid certain apps refusing to work on `userdebug` for (fake, misguided) "security reasons".

[^1]: On GrapheneOS, the USB channel is further restricted to require the user to unlock the screen in addition to connecting via USB, even if the connecting client was already marked as trusted previously.
[^2]: This can be automated e.g. by a script running on the USB client machine. However, on GrapheneOS this is reduced to semi-automation due to the aforementioned security requirement of having to unlock the screen each time.
