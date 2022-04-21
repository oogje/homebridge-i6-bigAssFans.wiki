### Background and Status

This plugin was created to enable HomeKit control of an i6 model fan when there were no plugins for it.
The i6 communicated with a binary protocol rather than the textual protocol used by the Haiku series fans.

Sometime around late March / early April, 2022 a firmware update became available for Haiku series fans which changed their protocol to be the same or similar to the i6.  People who updated their firmware found they could no longer control their fans with HomeKit/Homebridge.

On a hunch [@pponce](https://github.com/pponce) ran the i6 plugin with his Haiku fan and it basically worked.  So we've been trying to make the "i6" plugin more of a generic Big Ass Fans plugin.

### Bug Report Notes

* debug level set for two fans produces output only for one of them

>>https://github.com/oogje/homebridge-i6-bigAssFans/issues/3#issuecomment-1094484617

>>cannot reproduce

* Occasionally HomeKit will briefly show the light (if equipped) or the fan auto switch (if configured) on even though they are actually off.

>>reproducible with Haiku I on iOS 15.4.1
