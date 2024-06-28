In our previous blog post ([Part 1](https://redfoxsec.com/blog/wi-fi-hacking-part-1)) of the Wi-Fi Hacking series, we went through setting up our Alfa card, decloaking hidden SSID’s, passively capturing handshakes and cracking the passphrase using aircrack-ng. Here, we are going to perform an active deauth attack on a WPA-2 PSK Wi-Fi Network, capture the handshake and then try to crack the passphrase using hashcat. 

We’ll start off by running airodump-ng on 2.4Ghz by using the ‘–band b’ option.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/3ea528c3-9c45-4858-8f23-ed0aeae37c63)

We can see a lot of wireless frames being captured.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/37c7fb41-508f-4013-98f3-e0ce7c76d208)

We are going to target the AP with the ESSID of Wireless PT for our demonstration.

We’ll use airodump-ng again, this time with the -d, -c and -w flags to specify our AP MAC address, the respective channel number and the output filename.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/22f870ce-a75e-4c98-adb0-47b7ecd61e27)

A client/STA is required to be connected to the target AP in order to perform active deauth attacks. We can see that an STA is connected to our AP from the frames being captured by our alfa card.  

We’ll go through how a deauthentication attack works before actually performing it.

## **What is a Deauthentication (Deauth) Attack?**
 
The IEEE 802.11 protocol contains the provision for a deauthentication management frame. These management frames are not encrypted (except for IEEE 802.11w). This message indicates that the sender wishes to terminate the wireless connection to the receiver. An attacker can spoof the STA’s MAC address and send a deauthentication frame to the AP. This effectively disconnects the STA from the AP. The STA tries to reconnect to the AP after a short while. When this happens, we can capture the 4-way handshake and try to crack the passphrase. Now that we have covered the theory in brief, we can move forward with the attack. 

We can use aireplay-ng tool on a new terminal to send deauth frames as shown below. 

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/e99aa85e-70ef-4edc-b398-d6faaef7679f)

The STA disconnects from the AP and reconnects after some time. Airodump captures the 4-way handshake during reconnection.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/7a4c61b5-1bc5-4cfb-92ed-55deccbdc57e)

We have successfully captured the 4-way handshake between the STA and AP. Now, we can proceed to crack the passphrase. We’ll need hcxpcapngtool from [hcxtools](https://www.kali.org/tools/hcxtools/) package to convert the airodump-ng’s output .CAP file to that of hashcat’s 22000 mode. We can install hcxtools package from Kali Linux’s default repo using the commands show below.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/be8d755e-1354-48d0-b7be-926b90f10ad2)

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/3b6900fe-21ba-4bd9-b070-6e8196ef1143)

After installing the package, we can use hcxpcapng tool to convert our ‘wifi_deauth-01.cap’ file to hashcat’s 22000 format.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/a783288d-7526-4df3-a302-f1ebeed95bbb)

We need to transfer the file to the host OS to utilize the GPU & download [hashcat](https://hashcat.net/hashcat/) on the host OS. For the word-list we will be reusing the one our previous blog.

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/8e802fce-aaac-4fa6-9c96-3efb648e7202)

![image](https://github.com/Redfox-Secuirty/Wi-Fi-Hacking-Pt.-2-/assets/173128884/15e5e5ed-982f-4641-a63b-48f6b574a815)

We successfully demonstrated a WPA-2 Deauthentication attack and managed to crack the passphrase too. We’ll get into other wireless attacks in upcoming blogs.

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“