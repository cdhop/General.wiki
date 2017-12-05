## Disclaimer

I am not a lawyer.  I am definitely not your lawyer.

Only apply the techniques described below to networks you own or have explicit (written) permission to perform WiFi security assessment techniques upon.

It is your responsibility to familiarize yourself with applicable laws before performing any/all of the techniques below.  I am not responsible for your actions.

## Explanation

WPA2 PSK is probably the most commonly deployed protocols used to secure wireless networks. It was designed and intended for use in homes and small offices.  PSK stands for Pre-Shared Key.  The pre-shared key is a shared secret that everyone who connects to the network must use.  The pre-shared key is usually between 8 and 63 characters in length.

WPA2 PSK is vulnerable to password cracking attacks if default or weak passwords/pass phrases are used.  The techniques described below are an example of exploiting this common weakness.

## Prerequisites 

We will be using the following tools during the course of this exercise:

* iwconfig (Used to inspect the available wireless network interfaces)
* iwlist (Used to obtain a list the available wireless networks [and their associated details] in your area)
* aircrack-ng (Used to capture and crack the pre-shared key)

I recommend using Kali Linux because all of these tools are pre-installed.

In order to capture (and crack) the pre-shared key you will need a wireless adapter that can be placed in 'monitor' mode.  Most wireless adapters operate in 'managed' mode, this means that it acts as a client that connects to an access point (which operates in 'master' mode).  'Monitor' mode enables a wireless adapter to capture packets without first associating with a network.  Not all drivers for wireless adapters support placing them into 'monitor' mode.  Chances are that it is unlikely that your preinstalled WiFi adapter cannot be easily placed into 'monitor' mode.  Look [here](https://wireless.wiki.kernel.org/en/users/drivers) to find wireless adapters whose drivers support 'monitor' mode.

## Demonstration

Note: You must run the following commands with root privileges.

### Identify your wireless adapter

    # iwconfig

This should generate output similar to the following:

    sample output

'wlan0' is probably your primary wireless adapter.  If you have attached an external wireless adapter (for example one known to be capable of being placed into 'monitor' mode), then you may want to use wlan1 for this exercise.

### Scan for available wireless networks

Run the following command:

    # iwlist <wireless adapter> scanning

This should generate output similar to the following:

    sample output

In order to target a wireless network, you should note the the Address, ESSID, and channel associated with that network.

### Set the wireless interface in 'monitor' mode

Run the following command:

    # airmon-ng start <wireless adapter>

This should generate output similar to the following:

    sample output

Hopefully, this will place the specified wireless adapter into 'monitor' mode.  You can check your adapters again using 'iwconfig', you should see that your specified wireless adapter now has a 'mon' appended to it.

### Capture traffic

With your wireless adapter now in 'monitor' mode, run the following command:

    # airodump-ng <wireless adapter in monitor mode> --bssid <target network address> --channel <target network channel> --write <output file name> 

You want to wait until airodump-ng has captured a four-way handshake (which occurs when a client device connects to an access point). It should look similar to the following:

    sample output

Once airodump-ng has captured a four-way handshake, then you can press 'Cntrl-C' to terminate the capture.

### Crack the PSK

Now we will use aircrack-ng to crack the pre-shared key.  In order to do this we need a list of common passwords.  I recommend using the '/usr/share/wordlist/rockyou.txt.gz' wordlist. If you use this wordlist, then copy and decompress it wit the following commands:

    # cp /usr/share/wordlist/rockyou.txt.gz .
    # gzip -d rockyou.txt.gz

Then run aircrack-ng to crack the pre-shared key with the following command:

    # aircrack-ng <capture output file> -w rockyou.txt (or another wordlist)

This should generate output similar to the following:

    sample output

The line with 'KEY FOUND!' shows the pre-shared key.

## Practical Exercise

Nothing teaches like doing it yourself.  Please use the steps/techniques above to crack my wireless lab.
I grant you permission to utilize the techniques above on my wireless lab access point.

The network name is: wireless-lab

## Conclusion


Happy Hacking!
