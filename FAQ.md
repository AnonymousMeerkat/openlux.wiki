## Openlux works, but the cursor is unaffected ##
This issue is caused by the fact that some drivers draw the cursor in the cursor/overlay planes, instead of the primary plane (which is the only plane that X11 clients - such as openlux - can access). While this offers an increase in speed (since the cursor is overlayed by the hardware, not the software), it means that the cursor cannot be gamma corrected as well.

To fix, use the `SWCursor` option in your xorg.conf, for example:

    Section "Device"
        ...
        Option "HWCursor" "Off"
        Option "SWCursor" "On"
        ...
    EndSection