.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver:

3. ドライバーをインストールする
=============================================

画面を表示するにはドライバーが必要です。SunFounder は、**Raspberry Pi OS** 、**Ubuntu** 、**Kali Linux** 、**RetroPie** で共通に使えるインストーラーを用意しています。インストーラーは OS とカーネルを判別し、適切なドライバーをダウンロードしてインストールし、設定を書き込みます。あわせて ``sf-tft`` というツールもインストールされ、後からタッチのキャリブレーション、画面の回転、セルフチェック、アンインストールが行えます。

準備
----

#. Raspberry Pi の電源を切ります。
#. 画面を 40 ピンの GPIO ヘッダーに差し込み、最後までしっかり押し込みます。
#. 電源を入れ直し、**Raspberry Pi OS** 、**Ubuntu** 、**Kali Linux** 、**RetroPie** のいずれかを起動します（RetroPie では **F4** で EmulationStation を終了し、ターミナルを開きます）。

インストール中は Raspberry Pi がインターネットに接続されている必要があります（インストーラーがドライバーをダウンロードするため）。

ドライバーをインストールする
----------------------------

#. Raspberry Pi で **ターミナル** を開きます（SSH で接続している場合はそのまま実行します）。

#. ``curl`` が使えるか確認します。Raspberry Pi OS には最初から入っています。Ubuntu と Kali では先にインストールが必要な場合があります:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. インストールコマンドを実行します。1 行すべてをコピーしてターミナルに貼り付け、**Enter** を押します:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

   ``sudo`` がパスワードを尋ねられた場合は、Raspberry Pi のパスワードを入力して（入力中は何も表示されません）**Enter** を押します。そのあと、インストーラーがお使いのディスプレイを尋ねてきます:

   .. code-block:: text

      [sudo] password for daisy:

      Which display do you have? (see the silkscreen)
        1) MHS-3.5inch Display-IPS  [default]
        2) MHS-3.5inch Display

   画面を裏返して、背面のシルク印刷（型番）を確認してください:

   * **MHS-3.5inch Display-IPS** （左の青い基板）→ ``1`` を入力します。1 が既定値なので、そのまま **Enter** を押してもかまいません。
   * **MHS-3.5inch Display** （右の黒い基板）→ ``2`` を入力して **Enter** を押します。

   .. image:: img/ips_tft_screen.png
      :width: 85%
      :align: center

#. スクリプトが終わるまで待ちます。OS とカーネルを判別し、適切なドライバーをダウンロードして設定を書き込みます。上記の選択以外は、実行中に何も入力する必要はありません。

#. 最後に再起動するか確認されます。``y`` を入力して **Enter** を押すと、Raspberry Pi が自動で再起動します。

#. 再起動後、3.5'' スクリーンにデスクトップが表示され、タッチのキャリブレーション画面が自動で開きます:

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

   :ref:`touch_calibration` に従って完了すれば、画面が使える状態になります。

.. note::

   * Raspberry Pi OS のデスクトップは Wayland で動作するため、3.5'' スクリーンは 2 つ目の出力として扱われ、HDMI モニターを接続したままにできます。
   * **Trixie Lite** イメージにはデスクトップがありません。画面にはコンソールが表示され、向きは :ref:`screen_rotation` で説明するオーバーレイパラメーターで設定します。

スクリプトが変更する内容
------------------------

参考までに、インストーラーは次の処理を行います:

* ディスプレイドライバーとデバイスツリーオーバーレイ（``dtoverlay=sunfounder-tft35ips`` ）をインストールします。
* 表示とタッチの設定を ``/boot/firmware/config.txt`` に書き込みます。
* ``sf-tft`` コマンド（``calibrate`` 、``cali-test`` 、``doctor`` 、``touch-map`` 、``uninstall`` ）をインストールします。

セルフチェック
--------------

画面が暗いまま、表示がおかしい、タッチが反応しないといった場合は、まずセルフチェックを実行してください:

.. code-block:: bash

   sudo sf-tft doctor

設定ファイル、ドライバーモジュール、表示出力、解像度、タッチデバイス、キャリブレーション状態、システムログを順に確認します。合格した項目は ``[ OK ]`` と表示されます。``[WARN]`` や ``[FAIL]`` が出た場合は、その直後に表示されるヒントに従ってください。

アンインストール
----------------

ドライバーを削除して元の状態に戻すには:

.. code-block:: bash

   sudo sf-tft uninstall

その後、再起動してください。ドライバー、オーバーレイ、ツール、設定項目が削除され、HDMI 出力で起動するようになります。
