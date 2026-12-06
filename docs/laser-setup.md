# Set up your laser

[Back to Adyburn](../README.md) · [Compatibility](compatibility.md) · [Troubleshooting](troubleshooting.md)

## Save your profile and bed size

1. Open **Laser setup** and select an available preset/controller profile.
2. Give it a useful name, such as your model and bed configuration.
3. Check **Bed width**, **Bed height**, **Output origin** and **Laser full-power scale** against the machine's actual setup.
4. Check the USB baud rate, or configure a supported TCP connection.
5. Click **Save laser settings**.

The canvas uses these dimensions. New projects reuse the saved setup; existing projects can carry different settings. Disconnect before changing a connected profile. Different models from one make can use different controllers.

## TwoTrees TTS-10

1. Select **TwoTrees TTS-10**.
2. Its preset is 300 × 300 mm, GRBL, full-power scale 1000 and 115200 baud. Confirm those match your controller and usable work area.
3. The output origin defaults to bottom left. Check direction and position with a small movement-only test.
4. Save and connect by USB as described below.
5. Use **Set XY zero** at your intended work origin. Use **Home** only with a working, configured homing system.

Before powered GRBL jobs, Adyburn checks the reported full-power scale and laser mode. If they do not match, save a test report and resolve the configuration using the machine's supported setup procedure. Adyburn does not silently rewrite firmware settings.

## LaserPecker 5

1. Select **LaserPecker 5** and check its 120 × 160 mm preset area and top-left origin against your actual work setup.
2. This USB interface requires firmware 8.0.0 or newer; the profile uses 460800 baud and scale 255.
3. Close LaserPecker Design Space and other PC/mobile connections using the machine.
4. Connect by USB and choose the intended LP5 diode or fibre source. Check frequency where applicable.
5. Begin with a small positioning test.

This is an LP5-specific path. Other LaserPecker models, rotary attachments and slide extensions are not covered.

## Connect by USB

1. Power the machine and connect a USB **data** cable.
2. Close other laser programs using the connection.
3. Click **Connect laser / USB** to open the connection controls.
4. Select the correct COM port; use **Refresh ports** if needed.
5. Click **Connect**, wait for identification and wait for **Idle** before starting.

If no port appears, check the cable, Windows device detection and the manufacturer's driver requirements. The separate CH341 installer applies only to suitable CH340/CH341 interfaces, not every laser.

## Supported GRBL network connections

Choose a matching GRBL-family profile, select **TCP**, enter its actual host/IP and configured TCP port, then save and connect. The COM-port selector is not needed for TCP.

Port 23 is an editable default. The endpoint must forward the required G-code, status and real-time commands. Adyburn does not discover arbitrary lasers or convert a vendor HTTP API into GRBL. Additional variants remain experimental and need model/firmware testing.

## Experimental Smoothieware v1 CNC

This adapter is restricted to **Smoothieware v1, CNC/GRBL mode, maximum S=1, USB**.

1. Check the actual machine configuration: `laser_module_maximum_s_value` must be `1`.
2. Select **Smoothieware**; the full-power scale is 1.
3. Only after verifying the machine configuration, tick **I verified Smoothieware maximum S is 1**.
4. Save and connect. The app reads firmware identity and live laser-module information.
5. Powered jobs require the live laser override to be 100% with automatic power enabled. Adyburn does not change those settings for you.
6. If it connects in **Alarm**, resolve the fault and use **Clear alarm** before **Home**. The remaining laser probe then completes.
7. Begin with a movement-only test.

25% power becomes a fractional value of 0.25. Movement-only tests and return travel use unpowered rapid moves. **Pause/Resume are unavailable**; STOP halts the controller and requires reconnection.

V2, other scales and other modes are not covered. Simulator checks have passed; physical hardware validation remains outstanding.

[Next: Your first project](first-project.md)
