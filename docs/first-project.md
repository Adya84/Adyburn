# Your first project

[Back to Adyburn](../README.md) Ã‚· [Laser setup](laser-setup.md)

## 1. Check your setup

Confirm the laser profile, bed size, output origin and physical work origin. Follow the manufacturer's enclosure, extraction and protective-equipment instructions. Keep the physical emergency stop accessible and supervise powered operation.

## 2. Add artwork

Drag an image or SVG onto the canvas, or click **Import**. You can also use **Rectangle**, **Ellipse**, **Line** or **Text**. For a first test, use a small sample design from the pack and keep it well within the bed.

## 3. Resize and position

1. Select the artwork and open the **Design** tab.
2. Enter **W mm** and **H mm**.
3. Keep **Lock aspect ratio** checked for proportional sizing, or uncheck it to set width and height independently.
4. Set **X mm** and **Y mm** if you need to reposition it.
5. Click **Apply position / size**.

**Undo** restores the previous edit. **Center on bed** changes artwork placement; it does not move the physical laser head.

![Design dimensions in the Adyburn inspector](images/adyburn-editor.png)

## 4. Set layers

Open **Cuts / layers** and set speed, power, passes and outline/fill options for the artwork's layer. New layers start at zero power. Use settings tested for your laser and material.

The toolbar **Power %** box and **Apply power** also change layer power. With artwork selected they affect its layer; with nothing selected they affect the layers used by the design. Turning off **Zero-power test** does not choose a power level for you.

## 5. Preview and estimate

Click **Preview** to see planned paths on screen. Click **Estimate job** for approximate motion time. Acceleration, controller overhead and return travel can add time.

For supported diode GRBL profiles, use the separate [Centre-dot preview guide](centre-preview.md). It intentionally enables a low-power beam independently of the job movement-only setting.

## 6. Test positioning with power off

1. Connect the correctly configured laser and wait for **Idle**.
2. Keep **Zero-power test** on.
3. Click **Start project** and review the confirmation.
4. The five-second countdown can be cancelled with **Cancel start** or **STOP**.
5. Check the resulting position, size and direction. There should be no engraving.

**Frame (power off)** in the laser controls checks the design's outer bounds. If positioning is wrong, stop and correct the profile/origin before a powered test.

## 7. Try a small engraving

1. Secure suitable scrap material and use known working settings.
2. Verify layer power, speed, passes and the source where applicable.
3. Turn **Zero-power test** off when you intend to engrave.
4. Click **Start project**, review the confirmation/countdown and stay with the machine.
5. Use **Pause/Resume** where the adapter supports them. After STOP, reconnect and recheck the origin before another job.

Investigate an unexplained Hold, Alarm or lost connection before retrying. Software STOP does not replace the physical emergency stop.

## 8. Finish and save

After successful completion, Adyburn returns to the **first engraving point**, with power off. It does not automatically return after STOP, a fault or a lost connection.

**Return to start (laser off)** requires the same valid successful-job connection and coordinates. Reconnecting, changing XY zero, homing or changing the profile invalidates the old return.

Use **File > Save project** to keep artwork, images, layers and machine dimensions in an `.ady` project. G-code export is also available for supported profiles.

[Next: Materials and updates](materials-and-updates.md)
