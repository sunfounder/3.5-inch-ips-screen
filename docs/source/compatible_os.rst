.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Compatible Systems and Raspberry Pi Boards
===============================================

The 3.5'' IPS screen is driven by SunFounder's unified driver (currently **v1.0.10**). The driver detects the system and kernel it runs on, so the same install command works on every supported combination.

These are the results of our tests with the 64-bit images:

.. list-table::
   :header-rows: 1
   :widths: 30 16 16 16 16

   * - Operating System (64-bit)
     - Pi 5
     - Pi 4B
     - Pi 3B / 3B+
     - Zero 2 W
   * - Raspberry Pi OS Trixie (Desktop / Lite)
     - ✔
     - ✔
     - ✔
     - ✔
   * - Raspberry Pi OS Bookworm (Desktop)
     - ✔
     - ✔
     - ✔
     - ✔
   * - RetroPie
     - ✘
     - ✔
     - ✔
     - ✔
   * - Kali Linux 2026.3 (X11 desktop)
     - ✔
     - ✔
     - ✔
     - ✘
   * - Ubuntu 26.10 (Desktop)
     - ✔
     - ✔
     - ✘
     - ✘

.. note::

   * **RetroPie** works on Raspberry Pi 4B, 3B / 3B+ and Zero 2 W — there is no RetroPie for Raspberry Pi 5. RetroPie is built on Raspberry Pi OS, so use the same install command; press **F4** on a keyboard first to exit EmulationStation and get a terminal.
   * Other systems and versions have not been tested. If the screen does not work on yours, send us your system and kernel version — see :doc:`/faq`.
   * The Raspberry Pi needs internet access while the driver is installed.

Which One Should I Choose?
--------------------------

* **First time with a Raspberry Pi?** Use **Raspberry Pi OS Trixie Desktop (64-bit)**. Everything in this guide is written with that system in mind.
* **Need a very light system without a desktop?** Use **Trixie Lite**. The screen then shows the console.
* **Ubuntu or Kali user?** Ubuntu Desktop works on Raspberry Pi 5 and 4B; Kali also works on the 3B / 3B+, but not on the Zero 2 W. On Kali only one screen can be used at a time.
* **Building a retro console with RetroPie?** RetroPie works on Raspberry Pi 4B, 3B / 3B+ and Zero 2 W (not on Raspberry Pi 5) — use the official RetroPie image for your board and the same install command.

Next Steps
-------------

* Prepare the hardware: :doc:`get_started/need_components`
* Install the system: :doc:`get_started/install_os`
* Install the driver: :ref:`install_driver`
