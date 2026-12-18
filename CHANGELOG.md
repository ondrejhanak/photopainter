# Changelog

What changed in each release; v1.0.0 lists what is new compared with Waveshare's firmware.

## Unreleased

- **Fixed:** photos copied in a drive mode that ended by pulling the cable, instead of ejecting the drive, were never shown first.

## v1.3.0 (2026-12-17)

- **Firmware version on the frame:** the "USB Drive" screen shows it, so you can check that an update worked.
- **Fixed:** a damaged photo whose EXIF data was shorter than one entry made the frame read up to 12 bytes past it (at worst a wrong rotation); found by fuzzing.

## v1.2.0 (2026-11-12)

- **PhotoPainter (B) support:** the 6-colour model (RP2350) gets the same features as the 7-colour one (RP2040), with its own file, `photopainter-6color-v1.2.0.uf2`. Photos are dithered against the panel's measured inks, and each photo's brightness is fitted to what the panel can show, so highlights and shadows keep their detail.
- **Converted photos follow the panel:** when the colours change (a new palette, or a card moved to the other model), photos are converted again instead of showing old colours.
- **Drive mode also ends on an unmount:** apps that unmount the drive instead of ejecting it (e.g. ForkLift) now return the card to the frame too, instead of leaving it in drive mode for 30 minutes.
- **Fixed:** a line in `settings.ini` starting with spaces was ignored.
- **Fixed:** plugged in with a flat battery, the frame restarted 8 s later instead of charging.
- **Fixed:** on the 7-colour frame, the screen memory could run short and leave the photo unchanged; it is now reserved in advance.

## v1.1.0 (2026-11-11)

- **Date on photos:** `show_date = yes` in `settings.ini` shows when a photo was taken, in the bottom-right corner.
- **Wake log on the card:** `.photopainter/log.csv` gets one line per photo change, USB session and battery event: battery voltage, timings, conversions, restarts ([docs/wake-log.md](https://github.com/ondrejhanak/photopainter/blob/master/docs/wake-log.md)).
- **Faster wake-up:** 1.5 s less per photo change on battery (two fixed waits removed).
- **Fixed:** plugging in USB while the frame was changing the photo on battery restarted it 8 s later.

## v1.0.0 (2026-11-06)

- **Photos straight from a phone or camera:** JPEGs are converted on the frame, once, and kept in a hidden folder.
- **USB drive mode:** hold the button for 3 seconds with a computer connected, copy photos, eject.
- **New photos first:** photos copied over USB are shown first, then the order goes on where it was.
- **Settings in `settings.ini`:** random (default) or natural name order, the interval between photos, language (English, Czech), bar colour and orientation (landscape or portrait).
- **Broken photos skipped:** a photo that cannot be shown is skipped and named at the bottom of the next one.
- **Battery warnings:** a battery icon when the battery runs low, a "Battery Empty" screen when it is empty.
- **Fixed:** a damaged or unreadable image made the frame restart and try the same file again, over and over.
- **Fixed:** on USB, a swapped SD card was never read; the card is now read again before every photo change.
- **Fixed:** the photo list was sorted with a wrong length, so only partly or past its end.
- **Fixed:** file names were read into buffers smaller than the length allowed.
- **Fixed:** four bugs in Waveshare's drivers: the RTC alarm flag was never reported, the SD card's chip select was never released, the SD driver switched the red LED, and a type typo broke builds on toolchains without BSD types.
