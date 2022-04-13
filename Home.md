### Background and Status

This plugin was created to enable HomeKit control of an i6 model fan when there were no plugins for it.
The i6 communicated with a binary protocol rather than the textual protocol used by the Haiku series fans.

Sometime around late March / early April, 2022 a firmware update became available for Haiku series fans which changed their protocol to be the same or similar to the i6.  People who updated their firmware found they could no longer control their fans with HomeKit/Homebridge.

On a hunch @pponce ran the i6 plugin with his Haiku fan and it basically worked.  So we've been trying to make the "i6" plugin more of a generic Big Ass Fans plugin.

### Bug Report Notes

* debug level set for two fans produces output only for one of them

>>https://github.com/oogje/homebridge-i6-bigAssFans/issues/3#issuecomment-1094484617

>>cannot reproduce

* when light Auto mode is on and light has been activated and is on at greater then 1%, then when adjusting the light level down, the light turns off and Auto mode deactivates prematurely when adjustment reaches 1%, rather than 0% as expected.

>>discord/@Klidec circa 4/12/2022

>>cannot reproduce
