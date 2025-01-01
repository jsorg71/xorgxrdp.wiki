
A bit about RandR and using xorgxrdp with nvidia_drv.so, the propitiatory Xorg driver that NVidia ships.
RandR is how window managers know the desktop size and how many monitors you have.

When using xrdp with nvidia_drv.so, xorgxrdp wraps nvida_drv.so.  Doing this everything works great for the most part.  The biggest area of issues is related to RandR.  The built in Xorg RandR function will crash Xorg if an output is created via RROutputCreate() from xorgxrdp.  I think this is because nvidia_drv.so stores some pointer extra data and dereferences a nil pointer.  Note, this is just my theory.  In nvidia's normal operation, this would never happen because nvidia_drv.so does the RROutputCreate() call and setup the pointer correctly.

The workaround.  When starting Xorg with the xrdp wrap, xorgxrdp sets the global boolean noRRExtension to true.  This caused Xorg to startup without the RandR extension.  The nvidia_drv.so driver happy starts up without the RandR extension.  Then soon after startup, xorgxrdp registers a X11 extension called RandR(actually XRANDR).  In this mode we can provide the RandR extension that window managers need and work around the ouput issue.  This is called LRANDR in xorgxrdp and enable when configuring xorgxrdp with --enable-lrandr.
This works fine with all the gaming and workstation cards.  Quatro, GTX, cards.  All cards except the GRID cards.

Another workaround for GRID.  nvidia_drv.so when used with the GRID cards does not obey noRRExtension.  It always has their RandR extension up and running so the LRANDR workaround will not work.  So another xorg.conf is used for these cards called xorg_nvidia_grid.conf.  That plus an environment variable XRDP_NVIDIA_GRID will tell xorgxrdp to just let nvidia_drv.so do there RandR and it will use the client side app xrandr is used to setup the monitors.

I believe NNVidia is using this design to force GRID users to license each GRID instance.  Without the license only one monitor can be created and with a license only 4 can be created.  Anyway xrdp want to let users comply with the NVidia license.
