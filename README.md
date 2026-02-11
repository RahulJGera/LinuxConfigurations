# Learning Linux Configurations
###	1. Adding Storage
	<code>
		fdisk -l
		parted /dev/nvme1n1
		(parted) mklabel gpt
		(parted) mkpart primary ext4 0% 100%
		(parted) quit
		
		mkfs -t ext4 /dev/nvmen1n1 

		mv -v /home /home1
		mkdir -p /home
		mount /dev/nvmen1p1 /home
		cp -vpr /home1/* /home

		blkid /dev/nvmen1n1
		vim /etc/fstab
	</code>
