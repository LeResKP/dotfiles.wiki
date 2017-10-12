# Tips
## Mount lvm2 partition

Run pvdisplay to get the __VG Name__

     pvdisplay /dev/sdXX

Run lvdisplay to get the __LV Path__

    lvdisplay [VG Name]

Now you can mount the partition

    mount [LV Path] /mnt
