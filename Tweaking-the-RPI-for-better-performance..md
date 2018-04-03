
Under /boot/cmdline.txt add the following entries to improve your PizeroKaraoke performance.

**Disables screen from going blank after a few minutes**

consoleblank=0

**Disables blinking cursor on screen**

vt.global_cursor_default=0





Under /boot/cmdline.txt add the following entries to improve your PizeroKaraoke performance.

** Sets the Pi framebuffer to CDG native resolution freeing VLC from having to scale images **

framebuffer_width=288
framebuffer_height=192

** Disable raspberry internal audio if using external usb card **

dtparam=audio=on