# Pre-meet assembly data

Backup location:
```console
ls /opt/data/Pre_meet.tar.gz*
```

To copy to `/home/train` folder:
```console
cd /home/train
rm -rf Pre_meet*
cp -a /opt/data/Pre_meet.tar.gz* .
tar -zxf Pre_meet.tar.gz 
```