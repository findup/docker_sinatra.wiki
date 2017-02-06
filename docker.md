# gentooでDockerを使うためのカーネル設定
    ERRO[0000] [graphdriver] prior storage driver "devicemapper" failed: devicemapper: Error running deviceCreate (CreatePool) dm_task_run failed

Dockerがデフォルトで使用するdevice mapperという仕組みをカーネルで有効にする必要あり
http://www.linuxtopia.org/online_books/linux_kernel/kernel_configuration/ch09s05.html

##
    FATA[0000] Error starting daemon: Error initializing network controller: Error creating default "bridge" network: package not installed

ネットワークブリッジ機能を有効にする必要あり

    → Networking support→ Networking options
    <*> 802.1d Ethernet Bridging

##
    WARN[0000] Your kernel does not support cgroup memory limit
    WARN[0000] Your kernel does not support cgroup cfs period
    WARN[0000] Your kernel does not support cgroup cfs quotas
    WARN[0000] Unable to find blkio cgroup in mounts
    WARN[0000] mountpoint for pids not found
    FATA[0000] Error starting daemon: Devices cgroup isn't mounted

control group(cgroup)の設定が必要
→ General setup→ Control Group support

## docker run時に以下のエラー

> docker: Error response from daemon: failed to create endpoint jovial_curie on network bridge: failed to add the host (vethb384ab1) <=> sandbox (vethd6ee7ce) pair interfaces: operation not supported.

    → Device Drivers→ Network device support
    Virtual ethernet pair device

http://forum.odroid.com/viewtopic.php?t=19429&p=129277

## プロキシ配下で証明書エラーが発生する場合
・プロキシのルート証明書がシステムに入っているか

    ca-certificates  update-ca-certificates

証明書をインストール後にdockerデーモンを再起動する