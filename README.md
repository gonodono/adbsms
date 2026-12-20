# adbsms

<!--suppress HtmlDeprecatedAttribute -->

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.webp" 
  alt="The app's launcher icon"
  align="right" />

A small and simple Android app with a `ContentProvider` that can act as a relay
between `adb` and the system SMS Provider, allowing for access workarounds in
certain problematic environments. For example:

- The shell may lack some or all of the necessary permissions, leading to
  possible `SecurityException`s and other failure modes.

- On Marshmallow and above, non-default apps can see only `inbox` and `sent`
  messages, and the shell could be constrained to the same restricted view.

This app handles the MMS and MMS-SMS Providers too, and, if your messaging
client is so designed, RCS might also be stored in the former.

<br />

## Contents

- [**Overview**](#overview)
- [**Examples**](#examples)
- [**Headless**](#headless)
- [**Minimal**](#minimal)
- [**Providers**](#providers)
- [**Download**](#download)
- [**Notes**](#notes)

<br />

## Overview

<br />

<!--suppress HtmlDeprecatedAttribute -->
<p align="center">
  <!--suppress CheckImageSize -->
  <img src="images/screenshots.png"
    alt="UI screenshots"
    width="35%" />
</p>
<div align="center">
  <sup><i>The app's UI, in light mode and dark.</i></sup>
</div>

### Access options

The app offers two levels of access to the system Providers:

- **Read-only**, by acquiring the `READ_SMS` permission

  This option is the most straightforward of the two. On Marshmallow and above,
  however, you'll be able to view only `inbox` and `sent` messages. (To clarify,
  `READ_SMS` does grant access to all three Providers.)

- **Full access**, by temporarily assuming the default SMS app role

  This one will get you full read and write access on each supported version,
  but your messaging will be largely nonfunctional for the duration. The sole
  fallback facility currently offered is incoming SMS handling.

After enabling the desired option, queries can be made as they normally are over
`adb` by replacing the authorities in your URIs with adbsms's unique variants;
e.g., `content://sms/…` becomes `content://adbsms/…`, etc. See the
[Examples](#examples) below.

### Accessory features

These aren't strictly relevant to the core function, but they might be handy,
especially if using adbsms on a personal device.

- A persistent status notification is available in both access modes. It's meant
  mainly so that you don't forget if you've set this app as the default.

While adbsms is the default SMS app, these options are also offered:

- Incoming SMS processing and storage to the system Provider. MMS and RCS are
  not covered currently due to complexity and lack of a public API,
  respectively.

- Receipt logs and notifications for SMS and MMS, though those for the latter
  format are bare event notices with no actual message data. Nothing for RCS
  again because of the missing API.

### UI alternatives

If you'd rather toggle access options or any of the accessory features from the
shell, consult the [Headless](#headless) section. The status notification can be
[enabled and updated](#status-notification-updates) from there too, allowing for
completely headless configuration as well.

If you don't need any of these bells or whistles – e.g., if you intend for quick
and temporary command line usage, as in a script – the [Minimal](#minimal)
version might be preferable.

<br />

## Examples

You'll have to check `adb`'s documentation for details on all its possible
options, but these few examples should at least clarify the URI modification
necessary to access this app's Provider.

> [!NOTE]
> The app's UI can be closed while running queries and such. It's not involved
> in Provider operations.

To keep things brief, only the SMS Provider is demonstrated here, but the
authority substitution works the same for [the others](#providers) too.

### Read-only operations

To list the number and text for all (viewable) SMS messages:

```
adb shell content query --uri content://adbsms --projection address:body
```

Or just the `sent` messages:

```
adb shell content query --uri content://adbsms/sent --projection address:body
```

Or, to list all columns for the message with ID 137:

```
adb shell content query --uri content://adbsms/137
```

### Full access operations

If you've set adbsms as the default SMS app, you can also delete messages:

```
adb shell content delete --uri content://adbsms/137
```

Or update an existing one:

```
adb shell content update --uri content://adbsms/137 --bind body:s:"'Updated text'"
```

Or insert a new one:

```
adb shell content insert --uri content://adbsms --bind body:s:"'Draft text'" --bind type:i:3
```

### Schema and URIs

The `type` column in the last example corresponds to the `MESSAGE_TYPE_*`
constants from the [`Telephony.TextBasedSmsColumns`][contract] contract, the
values for which have been [collated][wiki-sms-type] for convenient reference.

The [wiki][wiki] contains additional information about available columns and
access points for each system Provider, along with links to official
documentation and source code. There are also a handful of examples that
demonstrate queries beyond the basic stuff here.

<br />

## Headless

The app's UI can be bypassed entirely, if desired. As with any app, both the
permission and the default app status can be set through the relevant Settings
pages manually or programmatically.

Alternatively, it can all be handled through the shell, as the rest of this
section demonstrates.

> [!CAUTION]
> The status notification is _not_ directly updated by headless operations or
> Settings changes. This must be handled manually with an additional command.
> See [Status notification updates](#status-notification-updates) below.

### Read-only setup

This option requires only a permission grant, and the command is the same on all
supported Android versions.

```
adb shell pm grant dev.gonodono.adbsms android.permission.READ_SMS
```

Should you need to revoke it later, change the `pm` command accordingly.

```
adb shell pm revoke dev.gonodono.adbsms android.permission.READ_SMS
```

### Full access setup

The default SMS app is managed as a `Role` on API levels 29 (Android 10, Q) and
above, and the applicable `adb` commands change at that same version.

#### API levels 29+

You'll want to reset the previous default once you're done. This command should
return (at most) one application ID.

```
adb shell cmd role get-role-holders android.app.role.SMS
```

To set this app as the default, we use the add command. Since this is an
exclusive role, add acts as a setter.

```
adb shell cmd role add-role-holder android.app.role.SMS dev.gonodono.adbsms
```

Call the add command again with the previous app when finished. If there wasn't
one set, you can use `remove-role-holder` instead, but you might get an
`Exception` if the system tries to do something with the new default without
first checking for a valid value. The remove will likely still work; it may just
complain afterward.

#### API levels < 29

The old method involves fiddling with `Settings.Secure` through `adb`.
Retrieving the current value is straightforward:

```
adb shell settings get secure sms_default_application
```

As is setting a new value:

```
adb shell settings put secure sms_default_application dev.gonodono.adbsms
```

Then call `put` again with the previous default when done, or `delete` if none.

Unfortunately, I'm not sure that this method is reliable everywhere, since the
`sms_default_application` key is hidden from the SDK. A potential fallback could
be had by launching the default app change action.

```
adb shell am start -a android.provider.Telephony.ACTION_CHANGE_DEFAULT --es package dev.gonodono.adbsms
```

Some form of UI interaction would be required since this does display a dialog,
though it is relatively simple and amenable to the standard automation tools.

### Accessory feature settings

<sup>_(Main app only)_</sup>

Each feature setting has a corresponding boolean flag; when `true`, the given
functionality is active.

<div align="center">
  <table>
    <tr>
      <td>Persistent status notification</td>
      <td><code>notifyStatus</code></td>
    </tr>
    <tr>
      <td>Incoming SMS/MMS notifications</td>
      <td><code>notifyReceipts</code></td>
    </tr>
    <tr>
      <td>Incoming SMS/MMS logs</td>
      <td><code>logReceipts</code></td>
    </tr>
    <tr>
      <td>Incoming SMS storage</td>
      <td><code>storeReceivedSms</code></td>
    </tr>
  </table>
</div>

The `call` command is used for these non-CRUD operations.

```
adb shell content call --uri <URI> --method <METHOD> [--arg <ARG>] [--extra <BINDING> ...]
```

`<URI>` should be a base content URI. Any of the main app's
[Authorities](#authorities) can be used, since the call is meant for its
Provider and won't go any further. The feature name is passed through
`<METHOD>`, and the optional `<ARG>` has dual use as both getter and setter, so
to speak. `<BINDING>` isn't used here.

As for `<ARG>`, if it's omitted, the call acts as a getter, and the result will
be a `Bundle` containing a single value. If `<ARG>` is included, the call acts
as a setter, and the given feature setting is updated with the new value.

For example, to get the current `notifyStatus` value:

```
adb shell content call --uri content://adbsms --method notifyStatus
```

Which, with the default value, returns:

```
Result: Bundle[{notifyStatus=true}]
```

To instead set `notifyStatus`, it's the same command with the `<ARG>` appended:

```
adb shell content call --uri content://adbsms --method notifyStatus --arg false
```

Setters return an empty `Bundle`. Returning `null` can cause `Exception`s in
some environments, and a token _success_ value would just be confusing.

```
Result: Bundle[{}]
```

### Status notification updates

<sup>_(Main app only)_</sup>

Updates for state changes are normally enacted automatically as a side effect of
UI interactions and callbacks. This CLI trigger allows for refreshing headlessly
instead.

If you plan to manage notifications without ever opening the UI, you'll need to
grant the necessary permission on API levels 33 (Android 13, Tiramisu) and
newer, through Settings or with:

```
adb shell pm grant dev.gonodono.adbsms android.permission.POST_NOTIFICATIONS
```

To fire, make a `call` to the `updateStatus` method with no `<ARG>`. The
internal function determines the current state on its own, so we don't need to
pass anything.

```
adb shell content call --uri content://adbsms --method updateStatus
```

As with the setters, this will result in an empty `Bundle`.

```
Result: Bundle[{}]
```

If you're handling everything from the shell and wish to keep the notification
current, you _must_ call `updateStatus` after every pertinent change, e.g., upon
first granting the `READ_SMS` permission, whenever `notifyStatus` is modified,
etc.

<br />

## Minimal

A zero-frills, no-UI version – adbsms.min – is provided in the `:min` module.
It's meant for [Headless](#headless) use in scripts, with agents, etc. The only
class it contains is the relay `ContentProvider`, and its access options must be
handled through Settings or the shell.

> [!CAUTION]
> The minimal app has _**no** status notification_. If you set adbsms.min as the
> default SMS app, you must remember yourself to reset the previous app when
> done.

Since there is no UI, adbsms.min doesn't have a launcher icon either, so you
likely won't see it in the regular app list of your average home screen.

The minimal app has a distinct application ID – `dev.gonodono.adbsms.min` – and
its own content [Authorities](#authorities), so it can be installed alongside
the main app, if need be.

This version also can assume the default SMS app role for full access, since it
has all the necessary components registered. However, none of the underlying
classes actually exist, and any attempts to run these components will result in
errors.

Consequently, the minimal app does _not_ offer the incoming SMS storage
fallback. Indeed, the default app is completely nonfunctional while adbsms.min
holds the role.

### Feature summary

<div align="center">

| Feature                        | Main app |       Minimal app        |
| ------------------------------ | :------: | :----------------------: |
| User interface                 |   Yes    | <sub><sup>No</sup></sub> |
| Headless operation             |   Yes    |           Yes            |
| Read-only access               |   Yes    |           Yes            |
| Full access                    |   Yes    |           Yes            |
| Persistent status notification |   Yes    | <sub><sup>No</sup></sub> |
| Incoming SMS/MMS notifications |   Yes    | <sub><sup>No</sup></sub> |
| Incoming SMS/MMS logs          |   Yes    | <sub><sup>No</sup></sub> |
| Incoming SMS storage           |   Yes    | <sub><sup>No</sup></sub> |

</div>

### Command line changes

The only differences here are the application ID and authority substitutions.

For instance, to set up read-only access, amend the application ID in the
command given [above](#read-only-setup).

```
adb shell pm grant dev.gonodono.adbsms.min android.permission.READ_SMS
```

The first query from the [Examples](#examples) would have the authority changed
thusly:

```
adb shell content query --uri content://adbsms.min --projection address:body
```

The second one similarly so:

```
adb shell content query --uri content://adbsms.min/sent --projection address:body
```

_Et cetera_.

<br />

## Providers

The app supports all three standard message Providers: SMS, MMS, and the MMS-SMS
Provider that deals in conversations (a.k.a. threads), which may reference
messages from either or both of the first two.

There is no public RCS API yet, and therefore no matching Provider either.
However, Google's Messages app – and perhaps other messaging clients as well –
apparently stores RCS in the MMS Provider, though that is its own specialized
behavior, as far as I know, not the system's.

### Authorities

This table lists all the system Providers and authorities currently supported,
along with the unique authorities for both the main app and the
[Minimal](#minimal) one.

<div align="center">

| Provider | Authority |   Main app   |   Minimal app    |
| :------: | :-------: | :----------: | :--------------: |
|   SMS    |   `sms`   |   `adbsms`   |   `adbsms.min`   |
|   MMS    |   `mms`   |   `adbmms`   |   `adbmms.min`   |
| MMS-SMS  | `mms-sms` | `adbmms-sms` | `adbmms-sms.min` |

<sup>RCS, if present, will be in the MMS Provider.</sup>

</div>

The main app simply prepends `adb` to the system authority. The minimal one both
prepends `adb` and appends `.min`; i.e., it "sandwiches" the system authority
between those affixes.

That last row is admittedly a bit clumsy due to bad planning on my part, mainly
'cause I forgot about that darn hyphen back when I launched this tool for solely
SMS. That said, I might change these at some point, but for now, I'm opting for
consistency, and not breaking things without good reason. If anyone finds these
too unwieldy, please file an [issue][issue] to that effect.

<br />

## Download

Each new version is accompanied by [a GitHub release][latest] with assets that
contain `apk`s of release build variants of both `:app` and `:min` signed with a
debug key, which is the current setup in each module's `build.gradle.kts`. These
apps aren't published anywhere, as they're intended to be sort of homebrew tools
for developers and power users, and the unusual configuration is used to apply
ProGuard and whatnot to "unsigned" builds.

> [!NOTE]
> Signing these APKs with a debug key means that the key is going to change for
> each release. Any existing prior versions must be uninstalled before
> upgrading.

I'm not encouraging anyone to prefer the pre-built APKs; they're simply a
convenience for users who don't have the setup available to do it themselves, or
anyone who just wants a quick test. They're assembled using GitHub Actions and
[this local workflow][workflow], so you can be reasonably certain that there are
no malicious injections or modifications.

The GitHub releases for automated builds will be created by user
`github-actions`, whose name links to https://github.com/apps/github-actions,
which actually redirects elsewhere if followed. Workflow execution details can
be found on [the Actions tab][actions].

<br />

## Notes

<details>
  <summary>Subsections</summary>

- [Minimum Android versions](#minimum-android-versions)
- [Full access limitations](#full-access-limitations)
- [Supported Provider operations](#supported-provider-operations)
- [Proper APK signing?](#proper-apk-signing)
- [Restoring app icons?](#restoring-app-icons)
- [Other system Providers?](#other-system-providers)
- [Bug reports](#bug-reports)
</details>

Items with headings ending in question marks are soliciting user feedback.

### Minimum Android versions

The `minSdk` for the `:app` module is 24 (Nougat). If you need that to be lower
and you're cloning the repo, I'll assume that you can figure out where to add
the necessary checks and such. If anyone really needs the pre-built APK to
support prior versions, [file an issue][issue] as a request for the desired
minimum and I'll see what I can do.

The `minSdk` for the `:min` module is 19 (KitKat), which is the version that
introduced the official SMS API. I doubt that anyone is running anything that
old anymore, but it would be the same code with any newer version too, so might
as well.

### Full access limitations

If you plan to use the **Full access** option in order to get at the hidden
message types, you should know that not all SMS apps utilize each one. Though
most use `inbox` and `sent` consistently, it seems that many apps don't use
`draft` and/or the others at all. Apparently they save those messages to
internal storage instead, for whatever reason. Just a heads-up.

### Supported Provider operations

I haven't implemented every possible `ContentProvider` operation in either [the
main `AdbSmsProvider`][provider] or [the minimal one][provider.min], but they do
cover all the required overrides. I _think_ that should be sufficient for
everything that `adb` can do, but if you find something I've missed, please
[file an issue][issue] for it.

### Proper APK signing?

I originally avoided properly signing the pre-built APKs only because I didn't
want to have to mess with yet another key. I recently remembered, though, that I
already have one from a separate gonodono project here, so I'm considering it
for adbsms.

If you're savvy enough to be using this in the first place, you're clearly smart
enough to _not_ install this app unless you've downloaded it straight from here.
However, I'm becoming increasingly convinced that it's not a great idea to leave
these unsigned anyway, especially with the rise of agents and their proclivity
for devising novel applications and exploits.

I don't foresee any problems if I do start signing with a static key, but I'll
wait until release 0.0.15 to give users a chance to [object][issue] if it's
going to cause issues.

### Restoring app icons?

Prior to the addition of the `:min` module, I'd been "golfing" the main app,
i.e., shrinking its APK file by various means. At some point, I removed all but
one icon resolution, so any device that isn't using that particular DPI is
scaling the only available raster image.

I'd imagine that most people are using this as a temporary tool and don't really
care what the icon looks like, but if it's causing a problem for anyone, I can
easily restore those other resolutions (adds ~5kb). Please feel free to [file an
issue][issue] for it.

### Other system Providers?

Given that this app does little more than relay requests, it would be trivial to
extend this functionality to other Providers too, but I'm not sure if anyone's
having similar trouble with any of them.

- Alarm clock
- Blocked numbers
- Calendar
- Call logs
- Contacts
- Media store
- Settings

These are those that I think can be accessed through `adb`, at least to some
practical effect, anyway. If you might find it useful for adbsms – or a
separate, similar app – to handle any of these, please feel free to file an
[issue][issue] as a request.

### Bug reports

Please report any bugs or other problems encountered in using this project
[here][issue].

<br />

## License

MIT License

Copyright (c) 2026 Mike M.

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

[wiki]: https://github.com/gonodono/adbsms/wiki
[issue]: https://github.com/gonodono/adbsms/issues/new
[contract]:
  https://developer.android.com/reference/android/provider/Telephony.TextBasedSmsColumns
[wiki-sms-type]: https://github.com/gonodono/adbsms/wiki/SMS#type
[latest]: https://github.com/gonodono/adbsms/releases/latest
[workflow]: .github/workflows/build_and_release_apks.yaml
[actions]: https://github.com/gonodono/adbsms/actions
[provider]: app/src/main/kotlin/dev/gonodono/adbsms/AdbSmsProvider.kt
[provider.min]: min/src/main/java/dev/gonodono/adbsms/min/AdbSmsProvider.java