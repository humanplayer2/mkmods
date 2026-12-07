# ZUOYA GMK26

> ## Content
> [Introduction](#introduction)  
> [Out of the box](#out-of-the-box)  
> [VIA](#via)  
> [QMK?](#qmk?)
> [Photos](#photos)


## Introduction


![0](images/0.jpg)

More photos at the bottom.

Two top right keys can be replaced with a 2u Backspace. The plate cannot accommodate a stabilizer there, and none was included.

## Out of the box
Stabilizers are rattle-free. I hear no pings from the switches, neither when in place or when held to ear. The keycaps are dye-sub, with very clean legends everywhere.

Personally, I think the default sound profile is nice. Not the deepest, but not overly sharp. It's not quiet.

## VIA
The macropad works with VIA, and that's nice.

1. Download the latest version of the JSON file: [**ZUOYA_GMK26.json**](ZUOYA_GMK26.json) from this repository.  
   This file is sourced from the official [ZUOYA firmware downloads page](http://zuoya.top/qdxz_04161229_941).

   > ⚠️ If this JSON file doesn't work with your keyboard, you might have an older version of the hardware.  
   > In that case, try using one of the older JSON files available in the current folder

2. Open [usevia.app](http://usevia.app) in a Chromium-based browser.
3. Under `Settings`, activate `Show Design tab`.
4. Load the JSON file:
    - Go to the design tab.
    - Check that V2 definitions are disabled.
    - Drag-n-drop or `Load` the downloaded JSON file.
    - > **Optional**: Toggle between split Backspace and a single 2u Backspace to your liking. This can always be changed under `Configure > Layouts`.
5. Go to the `Configure` tab, authorize and remap your macropad!
    - > [Keychron has a VIA introduction](https://www.keychron.com/blogs/archived/how-to-use-via-to-program-your-keyboard).



> ### VIA errors on Linux
> If you get errors in VIA reading
> - `NotAllowedError: Failed to open the device`, and
> - `Received invalid protocol version from device`, then:
> 1. Open a tab to `chrome://device-log/` and look for `Failed to open '/dev/hidraw1': FILE_ERROR_ACCESS_DENIED`, perhaps with another number than `1`.
> 2. In terminal, run `sudo chown $USER:$USER /dev/hidraw1` (with the right number).
> 3. Reload the VIA page and re-authorize the board.

## QMK?

### Source from Zuoya

The official ZUOYA Store on AliExpress sells this macropad stating that it supports **"QMK/VIA"**. I've contacted the store to see if I can get a hold of some QMK source code, because being able to flash a home-compiled QMK firmware would give me ~~satisfaction.~~ a sense of power. Honesty first. 

_Update 1_:
 An inquiry about both VIA JSON and QMK source was replied to with a promise that they send it to my email. It never arrived, on either of the mails I provided. I've sent a number of reminders, and have now opened a refund request, citing missing items.

_Update 2:_
I was just asked to return it. I didn't, as it's for a friend. I gave up on the communication.

> TODO: Write a review on AliExpress scolding them.

_Update 3:_
> TODO: Add screenshot of conversation from Alibaba where Zuoya rep concludes with "sorry".

### Real QMK?

[u/ArgentStonecutter](https://www.reddit.com/user/ArgentStonecutter/) suggested to test whether the pad is running real QMK underneath (or some alternative firmware that can interface with VIA). [Their suggested test](https://www.reddit.com/r/BudgetKeebs/comments/1gd85lo/comment/lu0u5hz/) is to check whether tap-hold keys are supported. Gladly, they are: through `Special > Any`, I assigned a key `LT(1, KC_BSPC)`. It sent `Backspace` when tapped, and activated `Layer 1` when held. This doesn't prove that the pad runs QMK underneath of course, but it fails to prove that it doesn't.

If it does run QMK, Zuoya should release the source code [to not violate the license as they seemingly are already](https://github.com/qmk/qmk_firmware/issues/24085).


## Photos

![0](images/0.jpg)

![0](images/1.jpg)

![0](images/2.jpg)

![0](images/3.jpg)

![0](images/4.jpg)

![0](images/5.jpg)

![0](images/6.jpg)

![0](images/7.jpg)

![0](images/8.jpg)

![0](images/9.jpg)

![0](images/10.jpg)

![0](images/11.jpg)

![0](images/12.jpg)

![0](images/14.jpg)

> [u/GI234](https://www.reddit.com/user/GI234/) shared photos of a GMK26 with better identification on both chips, but could unfortunately not find any documentation on them regardless.
> ![0](images/PCB_extra_1.jpg)
> ![0](images/PCB_extra_2.jpg)
> ![0](images/PCB_extra_3.jpg)

![0](images/13.jpg)

![0](images/15.jpg)

![0](images/16.jpg)

![0](images/17.jpg)

![0](images/18.jpg)
