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

Now you can use the router CLI.

    cli

After using the CLI you will want to save your configurations in order to survive a reboot. The config save command will save everything in /etc and /usr/local/etc.

    config save


#Setting up ISC-DHCP
The BSD router should have isc-dhcpd by default. The configuration can be found at /usr/local/etc/dhcpd.conf. First, enable isc-dhcpd with sysrc.

    sysrc isc-dhcpd_enable="yes"

Now you can configure DHCP. Here is a sample configuration for a 10.0.0.0/24 network.

    subnet 10.0.0.0 netmask 255.255.255.0 {
            option routers                  10.0.0.1;
            option subnet-mask              255.255.255.0;

            option domain-name              "rackmesa.boi";
            option domain-name-servers       10.0.0.20;
	    range 10.0.0.20 10.0.0.254;
    }

#ApacheDS
    wget http://supergsego.com/apache//directory/apacheds/dist/2.0.0-M23/apacheds-2.0.0-M23-x86_64.rpm

    yum install -y apacheds-2.0.0-M23-x86_64.rpm

    systemctl start apacheds-2.0.0_M23-default


#BIND
Install the BIND9 repos.

    yum install bind bind-utils -y

Configure /etc/named.conf with your domain information.

    zone "rackmesa.boi" IN {
       type master;
       file "/var/named/rackmesa.boi.zone";
       allow-update { none; };
    };

    zone "0.0.10.in-addr.arpa" IN {
       type master;
       file "/var/named/0.0.10.rev";
       allow-update { none; };
    };

Create zone files for whatever you specified.

Example /var/named/rackmesa.boi.zone file

    $TTL            86400
    @                    IN SOA            rackmesa.boi.  donteverquestionme@dankuscrank.us. (
    100     ; serial
    1H      ; refresh
    1M      ; retry
    1W      ; expiry
    1D )    ; minimum
    @                    IN NS             sk83r.rackmesa.boi.
    @                    IN A              10.0.0.20
    sk83r                IN A              10.0.0.20


Example /var/named/0.0.10.rev file

    $TTL    86400
    @                IN SOA          rackmesa.boi. donteverquestionme@dankuscrank.us. (
    100     ; serial
    1H      ; refresh
    1M      ; retry
    1W      ; expiry
    1D)     ; minimum
    @                IN NS           sk83r.rackmesa.boi.
    20               IN PTR          sk83r.rackmesa.boi.



Start BIND.

    systemctl start named