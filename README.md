# 5k2k@180hz with SAMSUNG Odyssey G75F 40'' on macOS

It was observed that 5k2k@180hz is not consistently supported in macOS with monitor SAMSUNG Odyssey G75F 40'':
  - https://www.samsung.com/us/monitors/gaming/40-inch-odyssey-g7-g75f-wuhd-180hz-curved-gaming-monitor-sku-ls40fg75denxza/

It was tested on macOS 25.6 with:
  - MacBook Pro 2019 16'' (https://support.apple.com/en-us/111932): works with EDID override
  - MacBook Pro M5 14'' (https://support.apple.com/en-us/126318): works from the box

In both cases the connection matters:
  - any USB Type C to DisplayPort v1.4+ cable should work, e.g. this one:
    - https://www.cablematters.com/pc-1740-124-vesa-certified-usb-c-to-displayport-21-dp40-cable.aspx

  - these USB Type C to HDMI cable and adapter work in Windows (Botocamp), but 5k2k@60hz is maximum in macOSß:
    - https://www.cablematters.com/pc-1624-122-usb-c-to-displayport-21-adapter.aspx
    - https://www.cablematters.com/pc-1663-124-usb-c-to-8k-hdmi-cable.aspx

  - upgrading the firmware and Cable Matters support didn't manage to achieve 5k2k@180hz:
    - https://kb.cablematters.com/index.php?View=entry&EntryID=147


## TL;DR

0. connect the monitor via DisplayPort and the laptop via USB-C

1. download and install AW EDID Editor and BetterDisplay
    - https://www.analogway.com/products/aw-edid-editor
    - https://betterdisplay.pro/

2. in BetterDisplay export EDID data as a binary file

3. in AW EDID Editor open this file, adjust the config, and save it

4. in BetterDisplay override EDID with this file, and apply the config


## BetterDisplay

![](export-EDID.png)

> EDID Retrieval method does not make much difference.


## AW EDID Editor

It was observed that the VRR `Max V. Rate (Hz)` and the resulting maximum refresh rate achieved in the DisplayID Extension `Timing Type I` must match in order for macOS to enable the variable reshesh rate with this resulting maximum. Before clocking it to 180, with initial parameters it was 95 Hz, and VRR 48-95 only worked with `Max V. Rate (Hz)=95`.

### 5k2k@180hz

![](5k2k@180hz.png)

DisplayID Extension / Timing Type I / Timing:
  - Pixel Clock: 2028,25
  - H. Active Pixels: 5120  
  - V. Active Lines: 2160
  - H. Blank: 56
  - V. Blank: 17
  - H. Front Porch: 8
  - V. Front Porch: 3
  - H. Sync Width: 32
  - V. Sync Width: 8
  - H. Pol: +
  - V. Pol: -

> Any DisplayID Extension block can be used: newly created (in case of I2C) or predefined (in case of OS managed).


### 5k2k@120hz and 5k2k@60hz

![](5k2k@120hz@60hz.png)

CEA Extension / Video Data Block:
  - CEA 5120x2160p (64:27) 60Hz
  - CEA 5120x2160p (64:27) 120Hz

> Add them.


### 48-180 VRR

![](48-180-vrr.png)

EDID Base / Detailed Descriptor / Block Descriptor / Block 2 / Block Descriptor Type / Display / Range Limits:
  - Min V. Rate (Hz): 48
  - Max V. Rate (Hz): 180
  - Min H. Rate (Hz): 430
  - Max H. Rate (Hz): 430
  - Max Pixel Clk: 2350
  - Video Timing Support: Range Limits Only

> These are predefined defaults.

