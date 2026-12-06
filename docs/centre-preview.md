# Centre-dot preview

[Back to Adyburn](../README.md) · [Laser setup](laser-setup.md)

Available in **0.5.3** for diode lasers on supported **GRBL-family profiles**. The on-screen **Preview** button is unchanged.

## How to use it

1. Connect the correct diode laser and wait for Idle. Verify the bed, work origin and direction first.
2. Select the artwork to centre on. Select multiple objects for their combined bounds, or leave nothing selected to use the whole design.
3. Enable **Diode aiming** for this connection. Only enable it for a diode laser, not CO2 or fibre.
4. Choose **Dot power %**, independent of layer power. The range is 0.1–1%, initially 0.5%; output rounds down to the controller's resolution. A value that rounds to zero is refused.
5. Click **Centre preview**. The head travels with power off, waits for fresh Idle, then enables the actual low-power engraving beam.
6. Click **Stop preview** to turn the beam off. Normally the connection remains open and the head stays at the centre.

The target is the centre of the artwork's bounding box, not its filled-area centroid. Artwork must be inside the configured bed. This moves the head, not the design or the work origin.

## Separate from job power

Centre preview intentionally uses the real beam even if **Zero-power test** is enabled for jobs. Layer powers and material presets are not changed. Jobs and other laser operations stay blocked until preview ends. Diode confirmation must be enabled again after disconnect/reconnect or a profile change.

Stopping during travel or while a command is unacknowledged halts/resets the controller and requires reconnection. Full STOP, controller faults, Hold/Door and lost connections also interrupt the preview; it is not automatically resumed.

## Physical safety and limits

**Low power can still mark or burn.** Follow the manufacturer's enclosure and protective-equipment guidance and supervise the beam. A cable disconnect or host failure can leave the controller's beam on; use the physical emergency stop or laser-disable control. Software cannot guarantee shutdown over a lost link.

This feature is not for CO2/fibre and is not implemented for LP5 or Smoothieware pointer control. Existing LP5-specific controls remain separate. Simulator tests do not replace real-machine validation.
