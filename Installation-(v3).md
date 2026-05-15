_These are the instructions for installing V3 of RWSOLS._

Ready to get the Remote Wake/Sleep-on-LAN Server (RWSOLS) installed? OK! You should read the [[terminology|Terminology]] page first, so you know what we're talking about. Done? Cool.

# Setting up the Remote Machine(s)
You'll need to get your remote machine(s) set up to support WOL Magic packets. If you're using a Windows remote machine, and you want to be able to put it to sleep Remotely, too, you need to set that up.

* Ensure that the remote computer(s) supports Wake-On-Lan (WOL) functionality. You may need to boot into the BIOS and permit the computer to be woken up via the network interface. This will look different on nearly every BIOS. You also need to configure the network interface from within the OS to not go into power save mode, and to support Wake events from magic packets. HowToGeek has a [good tutorial](https://www.howtogeek.com/70374/how-to-geek-explains-what-is-wake-on-lan-and-how-do-i-enable-it/) showing how to enable WOL functionality.
* If the remote computer is Windows 8/10/11, you might need to change some settings to make it reply to ping requests (or else you won't know when it has woken up, and the webapp won't be able to ascertain its state). Follow [these instructions](https://www.howtogeek.com/howto/windows-vista/allow-pings-icmp-echo-request-through-your-windows-vista-firewall/) to make it reply.
* If you want to be able to put your computer to sleep remotely, in addition to being able to wake it up, you need to install and run the Sleep-on-LAN application server. Download the Sleep on LAN software ([original download link](http://www.ireksoftware.com/SleepOnLan/)) ([v1.1 alt download link](http://www.jeremyblum.com/wp-content/uploads/2013/07/SleepOnLan.zip)) and run it on your windows computer.  Set it to launch at boot so that it will always be ready to go.
* If the Remote computer is Windows 10/11, its Sleep settings may prevent it from supporting Wake-On-LAN. You can fix this by disabling "Fast Boot". You can find instructions how to disable Fast Boot, [here](http://www.tenforums.com/tutorials/4189-fast-startup-turn-off-windows-10-a.html).

# Setting up Hard Power Control with a GPIO Relay (Optional)
If you want to be able to perform hard power cycles on a remote machine (fully cutting and restoring AC power), you can connect a GPIO-controlled relay to your Raspberry Pi. This is useful for machines that may become completely unresponsive and need a full power cycle to recover.

## Hardware Required
* A [Digital Loggers IOT Relay](https://www.digital-loggers.com/iot2.html) (or equivalent GPIO-controlled relay with a "Normally On" outlet)
* A jumper wire connecting a Raspberry Pi GPIO pin to the relay's control input
* The remote computer's power cable plugged into the relay's **"Normally On"** outlet

## How It Works
* When the GPIO pin is LOW (default state), the relay is de-energized and the "Normally On" outlet has power — the computer operates normally.
* When the GPIO pin is driven HIGH by RWSOLS, the relay energizes and the "Normally On" outlet loses power — the computer is hard powered off.
* If the Pi reboots or loses power, the GPIO returns to its default state (input/low), the relay de-energizes, and the "Normally On" outlet regains power. This fail-safe behavior ensures the controlled computer is not left permanently without power.

## Configuration
In your `config.php`, add the `$COMPUTER_RELAY_GPIO` array alongside your other computer arrays. Set each entry to the BCM GPIO pin number controlling that computer's relay, or `NULL` if that computer does not have relay control:
```php
// GPIO pin for hard power relay control (NULL if not connected)
$COMPUTER_RELAY_GPIO = array(17, NULL);
```
In the example above, the first computer is controlled by GPIO 17, and the second computer has no relay control.

## Permissions
The `www-data` user (which runs the Apache web server) needs permission to control GPIO via a dedicated helper script. The setup script handles this automatically by:
1. Installing the `rwsols-relay` helper script to `/usr/local/bin/rwsols-relay`
2. Adding `www-data` to the `gpio` group
3. Creating a sudoers rule (`/etc/sudoers.d/rwsols-gpio`) allowing `www-data` to run only the relay helper without a password

If you need to set this up manually:
```bash
sudo install -m 755 rwsols-relay /usr/local/bin/rwsols-relay
echo 'www-data ALL=(root) NOPASSWD: /usr/local/bin/rwsols-relay' | sudo install -m 440 /dev/stdin /etc/sudoers.d/rwsols-gpio
sudo usermod -aG gpio www-data
sudo reboot
```
The `rwsols-relay` helper script wraps `pinctrl` (included with Raspberry Pi OS Bookworm) and restricts operations to get/on/off exclusively on pins declared in `config.php`'s `$COMPUTER_RELAY_GPIO` array — any other pin is rejected with an error.

# Setting up the Network and Router
If you want to wake/sleep your machines from outside your network, you'll need to setup static DHCP leases, port forwarding, NAT Loopback, and a dynamic DNS service.

* Log into your Router’s administration panel (in most scenarios you can do this by visiting your Gateway IP from your browser). Find the status page and locate the listing of attached clients. Identify your Raspberry Pi and your computer by their hostnames, and copy down their MAC addresses, and IP addresses. In the screenshot below, the hostname of the computer I want to control is “PHOENIX” and the Pi’s hostname is, appropriately, “raspberrypi.” This will vary by router, but the listing will look something like this (Note: I blurred out some of my personal info):  
[[images/DHCP.png]]
* Now, find the “DHCP Reservation” or “Static Leases” list in your router’s administration panel. You’ll configure your router to always assign your remote computer and the raspberry pi the same IP address every time they connect to the network. This ensures that you’ll be able to reliably forward data to them through the router. It will look something like this. You can use the currently assigned IP addresses, just make sure that you reserve them for those MAC addresses:  
[[images/static_leases.png]]
* Next, find the port forwarding configuration screen in your router’s administration panel. You’ll want to route the HTTP port (TCP 80) and HTTPS port (TCP 443) to the Raspberry Pi's IP. These ports will be used to send data to the Raspberry Pi. You’ll also need to forward any remote service ports that you want to use to access the remote computer. If your ISP blocks incoming traffic on port 80 and/or 443, you can route an arbitrary external port to the internal port 80 or 443 on your Raspberry Pi. If you do this, when you eventually access the WOL server, you’ll need to specify the port, like this: wol.example.com:5000. NOTE that if you do this, automatic encryption setup will NOT be possible, so I strongly recommend that you route external port 80 to your Pi if you can. Route the appropriate port for whatever services you want to access on the remote computer. In the screenshot below, I’ve routed port 32400 for Plex Media Server on my Desktop computer that the Pi will will wake up. If you wanted to access an SSH server or SFTP server running on the remote computer, you could additionally route port 22. You can find a listing of ports used by various services on [wikipedia](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers). Note that you can always use an arbitrary external port and route it to appropriate internal port. For example, if you wanted to externally access the SSH interface on your desktop, you might consider forwarding external port 5022 to internal port 22 of that computer, since bad actors like to scan the web for open SSH ports and try brute-force attacks on them.  
[[images/port_forwarding.png]]
* Ensure that NAT Loopback is enabled on your router. This is necessary for the automatic cert script setup. Most modern routers support this, but you might have to turn it on if it isn't enabled by default.

# Picking a Domain Name and a Dynamic DNS Updating Strategy
Your home network is connected to the internet via your router. The WAN port of your router connects to your ISP via a modem, and is assigned a public-facing IP address. If this IP address is static (unchanging) then you can simply point a domain name that you own at this IP address, and you'll be able to access it using that URL. However, most residential ISPs will not assign you a static IP unless you pay extra for the privilege. Instead, your home's public-facing IP is "dynamic" - it is likely to change whenever your modem power-cycles, or at any other interval the ISP deems fit. If your public-facing IP address is constantly changing, then how can we point a URL at this IP? The answer is to use a "Dynamic DNS Service". These services use a small application within your home network to periodically query for your public-facing IP and automatically update your domain name's DNS record to point at your new IP when it changes. This ensures that when you navigate to your URL (like wol.example.com), it will be pointing at your home network's public facing IP.
  
Before you decide on your preferred approach for updating your DNS entry, decide what kind of URL you want to use. You can either use a free service like no-ip.com (described below) to get a URL like yoursite.no-ip.org, or you can use your own domain/subdomain. For instance, if you already own a domain like `johnsmith.com`, you might as well just create a subdomain like `myhome.johnsmith.com`. You're paying for the domain anyways (subdomains won't cost you any extra), and it will be easy for you to remember. Or, you could also just buy a dedicated domain to point at your home, like `johns-home.com`. Domains have become very affordable in recent years, with .com domains costing only about $10/year. Note that if you plan to enable encryption for your WOL server, and your ISP blocks port 80 traffic, then you must use a domain provider that allows you add DNS TXT records to authenticate a signed certificate. I don't think that the free no-ip.com allows you to do this. If using your own domain name, I suggest transferring your registration to a registrar that natively supports synthetic DDNS records. I personally use Cloudflare as my registrar and DNS provider, which does [support API-based Dynamic DNS changes](https://github.com/sciguy14/Remote-Wake-Sleep-On-LAN-Server/wiki/Notes-and-FAQs#cloudflare-ddns).
  
  
You have two options for how to configure a Dynamic DNS updater client:
1. Run ddclient on the Raspberry PI that is hosting your WOL server.
2. Use a dynamic DNS updating service that is built into your router, if available.
  
Option 1 is nice because it keeps all the related functions of the RWSOLS on your Pi. Option 2 is nice because it will continue to work even if you stop needing a WOL Pi server. Option 2 is also more likely to "just work", but it limits the providers that you can use. Instructions for both are provided below. 

## Dynamic DNS Option 1: ddclient on your Pi
If you decide to have your Pi update your DDNS entry, just make sure you've selected a domain name provider that is compatible with ddclient: https://sourceforge.net/p/ddclient/wiki/protocols. There are other methods for updating other providers from linux, but they aren't covered in these instructions. You'll follow instructions during the Pi software setup below to setup your ddclient config file.

## Dynamic DNS Option 2: Dynamic DNS Feature Built into your Router
Sign up for a dynamic DNS updating service that your router supports. Different routers support different services. In the screenshot below, I'm using DynDNS. Unfortunately, DynDNS no longer offers its free services, but NoIP.com does, and is supported by many routers. Another free option is [Dynu](https://www.dynu.com/en-US). Sign up for a free account, and get a URL that looks something like this: yoursite.no-ip.org. Once you’ve got your dynamic DNS account, find the Dynamic DNS (DDNS) updating screen in your router’s administration panel, and enter your account info. Now, you’ll always be able to access your home network, without knowing the IP addresses, and the router will handle automatically updating where the URL directs when your dynamic IP changes!  
[[images/DDNS.png]]
  
You're done setting up the network. Time to move on to setting up your actual Raspberry Pi Server!

# Setting up the Raspberry Pi
Now that your router is all set to handle everything, it’s time to get the Raspberry Pi setup. Please note, as of October 2026, RWSOLS is tested and confirmed to work on the "Bookworm" release of [Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/), with Apache 2.4.68 and PHP 8.2.35. It likely will not work correctly on pre 2.4.x versions of Apache, as Apache made several non-backwards-compatible changes to config file formats. I suggest you start with a fresh Pi (any model should work - I've tested this on Pi 3, 4, and 5) running Raspberry Pi OS Bookworm Lite. It should also work on the previous OS version (Bullseye). The correct software versions will be installed automatically by the setup script.
  
If you need to use older software for some reason, [Version 2.x](https://github.com/sciguy14/Remote-Wake-Sleep-On-LAN-Server/releases) of RWSOLS was tested on Raspbian Jessie and used PHP5/7.0/7.3.
  
* Setup your Raspberry Pi with Raspberry Pi OS Lite if you haven’t already, and get it connected to your network. I highly recommend using [the official Raspberry Pi Imager application to install the LITE version of the Raspberry Pi OS](https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager). When you run the imaging tool, do choose to apply OS customizations. Set your desired username and password, and configure Wi-Fi credentials if you will be using it over Wi-Fi. Since you are likely going to be using it headless, enable the SSH server. Write the image to your SD card.

## Installing RWSOLS with the Automatic Setup Script
* SSH into your pi using the credentials you configured during boot media creation, as its reserved DHCP local IP address.
* Update your Pi, and install Git: `sudo apt update && sudo apt upgrade -y && sudo apt install git -y`
* Reboot your Pi! This ensures that any new kernels that were installed during the upgrade process are applied: `sudo reboot`
* SSH back into the pi after it reboots, and ensure you are in the home directory: `cd $HOME`
* Clone this Repository to your home directory and then enter it: `git clone https://github.com/sciguy14/Remote-Wake-Sleep-On-LAN-Server.git && cd Remote-Wake-Sleep-On-LAN-Server`
* Run the setup script, which will perform the necessary package installation, configure permissions, and make adjustments to improve security. As with all scripts from the internet, I suggest you read it and understand it before blindly executing it!
`python3 setup.py`
* Follow the instructions in that script until it tells you it is done. The script will automatically handle setting up encryption with an automatically-renewing signed certificate if your Pi can be reached on port 80.
* If your Pi is not reachable on port 80, the script will give you additional options for installing a self-signed cert, or not enabling encryption.
* At the end of the setup process, you will provide a password that will be used to authenticate you, and you'll be dropped into a text editor for the config file where you can enter the IP/MAC/Name info for the computers you wish to wake/sleep.
  
You can now access your web site at the dynamic DNS URL that you specified! Enjoy Waking and Sleeping remotely.
