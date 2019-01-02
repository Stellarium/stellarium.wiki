If you are new to Stellarium: we were hosted at Launchpad until December of 2017 (https://launchpad.net/stellarium). There you can find notes about common problems found with slightly earlier versions of Stellarium. These include graphical problems with not-so-new computers or when you did not install current graphics card drivers.

* V0.16/0.17: https://answers.launchpad.net/stellarium/+faq/2910
* V0.14/0.15: https://answers.launchpad.net/stellarium/+faq/2734
* V0.13: https://answers.launchpad.net/stellarium/+faq/2570

## Recent issues

### OpenSSL problems in the Logfile, missing HiPS Surveys, cannot download additional star catalogs (Windows)

Solved after #260; repeated #269, #270, #533

0.18 series: If you want to configure HiPS surveys and the solar system objects list is empty, the logfile may show errors around
```
  qt.network.ssl: QSslSocket: cannot resolve TLSv1_1_client_method
  qt.network.ssl: QSslSocket: cannot resolve TLSv1_2_client_method
  qt.network.ssl: QSslSocket: cannot resolve TLSv1_1_server_method
  qt.network.ssl: QSslSocket: cannot resolve TLSv1_2_server_method
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_CTX_new
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_CTX_free
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_CTX_set_ssl_ctx
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_CTX_set_flags
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_CTX_finish
  qt.network.ssl: QSslSocket: cannot resolve SSL_CONF_cmd
  qt.network.ssl: QSslSocket: cannot resolve SSL_select_next_proto
  qt.network.ssl: QSslSocket: cannot resolve SSL_CTX_set_next_proto_select_cb
  qt.network.ssl: QSslSocket: cannot resolve SSL_get0_next_proto_negotiated
  qt.network.ssl: QSslSocket: cannot resolve SSL_set_alpn_protos
  qt.network.ssl: QSslSocket: cannot resolve SSL_CTX_set_alpn_select_cb
  qt.network.ssl: QSslSocket: cannot resolve SSL_get0_alpn_selected
```

Also, downloading more stars is not possible. After some timeout, nothing happens. 

2 solutions:
 - You need to install OpenSSL libraries e.g. from https://slproweb.com/products/Win32OpenSSL.html or elsewhere. (This site is not related to Stellarium.) Install at least the 32bit Lite package of OpenSSL version 1.0.2, NOT 1.1.0. Then compile Stellarium yourself.

 - Install a Beta package. Builds from 2018-08-26 and later have solved this by including the OpenSSL 1.0.2 library in the package.

### Lunar eclipse 2018-01-31 crashes (V0.17.0)
Reported in #63, #66, #92, #93, #94, #95, #98. Solved after #63.

In fact, any lunar eclipse crashes version 0.17.0 because in the move to Github a texture was lost. Please use any more recent version, or find the latest beta version at http://stellarium.org to see the most recent changes regarding Lunar eclipses.

Yes it is true, this WAS a bug. Please do not report again. 

### No Planets visible (V0.17, 0.18.[0-2], Windows, ANGLE version only)

https://github.com/Stellarium/stellarium/issues/273

Series 0.17 and 0.18 have a problem with the latest version of ANGLE on Windows, so that planets are not rendered correctly. Use the following workaround:

 - Install an older version, e.g. Stellarium 0.15.2, into a different folder like C:\Program Files\Stellarium_0.15.2. 

 - From the Stellarium 0.15.2 directory (C:\Program Files\Stellarium_0.15.2 in the example above), copy libEGL.dll and libGLES2.dll and place them into the Stellarium program directory (default C:\Program Files\Stellarium; overwrite the DLLs which had been installed). Now planets show up. :-) You can also uninstall the older version now.

Version 0.18.3 and later do not have this problem.

### Oculars plugin: Sensor size or ocular magnification scaling seems way off (V0.18.3)

We have changed the GUI to become more interactive. Unfortunately this introduced the default activation of "Lens#0". 

The easiest solution for now: ADD A 1-SCALING BARLOW LENS in the Oculars GUI:
 - Open the Lenses tab
 - Add a new lens: Name e.g. "None", scale factor 1.000
 - Use the [+]/[-] buttons at the bottom of the GUI panel to put this lens on top of the list. (This makes the 1-lens the default.)

