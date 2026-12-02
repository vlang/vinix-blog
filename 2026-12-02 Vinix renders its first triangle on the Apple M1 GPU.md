Vinix’s Apple M1 GPU driver has rendered its first frame on real hardware. On
November 30, we booted Vinix on an M1 MacBook Air and used OpenGL ES to draw a
multicoloured triangle on the laptop’s GPU.

![Vinix Terminal showing a passing Apple M1 render test, with part of the coloured triangle visible beneath it](images/apple-m1-gpu-triangle.jpg)

The photo shows the first test build. It copied the finished frame directly to
the framebuffer, so the desktop painted over part of the triangle in its next
redraw. We booted a follow-up build on the same MacBook Air and ran the demo
again. This time the frame stayed visible in its own Vinix window. [Original
announcement on X](https://x.com/v_language/status/2127448963456327986)

## From OpenGL ES to the Apple GPU

The demo uses Mesa 25.0.5 with the Asahi OpenGL driver. Mesa submits work
through `/dev/dri/renderD128`, which Vinix’s AGX kernel driver exposes. The
kernel driver manages the GPU’s memory mappings and queues and communicates
with Apple’s GPU firmware. On this Mac, Asahi Linux’s m1n1 bootloader provides
the hardware description that Vinix uses to bring up the GPU. [Mesa’s Asahi
driver](https://docs.mesa3d.org/drivers/asahi.html) · [Asahi Linux’s m1n1
guide](https://asahilinux.org/docs/sw/m1n1-user-guide/)

The test, `run-m1-agx-smoke`, draws the triangle offscreen, waits for the work
to finish and reads the pixels back. It reports `VINIX M1 AGX RENDER TEST: PASS`
only after checking a pixel inside the triangle and identifying an Apple M1
renderer. In the photo, Mesa reports `Apple M1 (G13G B1)`.

Hardware validation so far covers this rendering path on the base M1 MacBook
Air. The next hardware tests cover compute jobs, repeated submissions across
multiple GPU contexts and recovery after a GPU fault. [Hardware test record and
checklist](https://github.com/vlang/vinix/blob/master/docs/m1-agx-bringup.md#render-on-the-m1-2026-11-30)
