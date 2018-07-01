Boot into Single User Mode - reboot, e to edit bootloader, find linux16 command and append s for single user mode OR append init = /bin/bash to bypass root login into a shell.
		
How to secure BootLoader -

> #Vim /etc/grub.d/40_custom
> Set supertusers “root”
> Password root welcome
> :wq!
> #grub2-mkconfig -o /boot/grub2/grub.cfg
> (For Ubuntu - update-grub)`
> 	

To encrypt password in 40_custom file -

> #grub2-mkpasswd-pbkdf2
> Enter Password:
> Returns <PBKDF2 hash>
> #Vim /etc/grub.d/40_custom
> Set supertusers “root”
> password_pbkdf2 root <PBKDF hash>
> :wq!
		
