#Overview and Objective

#Diagram


#BSD Router
Download the image from https://bsdrp.net/downloads.

Then decompress the img into a stream and pipe it into dd to write it to a flash drive.

    xzcat BSDRP_full_amd64_vga.1.0.img.xz | dd of=/dev/[FLASH_DRIVE] bs=256k

Boot off of the flash drive.

Login with root and no password.

Install onto the hard drive.

    system install [HARD_DRIVE]

Reboot and log back in.

Use sysrc to allow Quagga (routing daemon manager) to run.

    sysrc quagga_enable="yes"
    service quagga start

Now you can use the router cli.

    cli

#ApacheDS
    wget http://supergsego.com/apache//directory/apacheds/dist/2.0.0-M23/apacheds-2.0.0-M23-x86_64.rpm

    yum install -y apacheds-2.0.0-M23-x86_64.rpm

    systemctl start apacheds-2.0.0_M23-default


#BIND
Install the BIND9 repos.

    yum install bind bind-utils -y

