NOTE THIS IS A PSUEDO README ,ONLY MEANT FOR THE DEV. (NOTING HIS STEPS IN HIS  ONGOING PROJECT)


__ create empty 50mb file fill with binary 0

I use nasm to create this 50mb 

times 586000 DB 0


After that install ventoy


open ventoy folder in the terminal 

and (loop) the .img 50MB binary file

lsblk should show loop on that .img file

run on terminal

ventoy2disk -i /dev/loopYOURIMG


after that
my current stage 
trying to boot the ventoy.img using Grub or chainloading it.

apperantly legency   PC are difficult ,so trying to use memdisk from syslinux

{
sudo apt install syslinux-common

sudo cp /usr/lib/syslinux/memdisk / 

} DID NOT WORK

-----------------------------------------------------
ONLY ONE OPTION left : MODIFIYING THE BOOT CODE LOGIC
-----------------------------------------------------
That is the project current stage

