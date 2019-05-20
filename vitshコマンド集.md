## virshコマンド一覧

#### ゲストOS作成（UNIX）
```
virt-install \
--name sentos7 \
--ram 4096 \
--disk path=/home/kvm/images/sentos7.img,size=30 \ \
--vcpus 2 \
--os-type linux \
--os-variant rhel7 \
--network bridge=br0 \
--graphics none \
--console pty,target_type=serial \
--location 'http://ftp.iij.ad.jp/pub/linux/centos/7/os/x86_64/' \
--extra-args 'console=ttyS0,115200n8 serial'
```

<br><br>


#### ゲストOS作成（Windows）
```
virt-install \
  --name win7_02 \
  --hvm \
  --virt-type kvm \
  --ram 2048 \
  --vcpus 2 \
  --arch x86_64 \
  --os-type windows \
  --os-variant win7 \
  --network bridge=br0 \
  --vnc \
  --vnclisten=0.0.0.0 \
  --keymap=ja \
  --noautoconsole \
  --disk path=/home/kvm/images/win7_02.img,size=50 \
  --cdrom /home/gend/Windows7_HP_JA_DVD.ISO
```

<br><br>


#### 仮想ディスク作成
```
qemu-img create -f raw test.img 20G
```


<br><br>


#### ゲストOS削除
```
（virsh 管理対象から外す）
virsh undefine centos7

（pool 名を確認）
virsh pool-list --all

（pool に紐づくデバイスを確認）
virsh vol-list defult

（pool に紐づくデバイスを削除）
virsh vol-delete --pool defult centos7.img

