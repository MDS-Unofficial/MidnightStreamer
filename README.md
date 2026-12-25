		 	__  __ _     _       _       _     _   ____  _                                      
			|  \/  (_) __| |_ __ (_) __ _| |__ | |_/ ___|| |_ _ __ ___  __ _ _ __ ___   ___ _ __ 
			| |\/| | |/ _` | '_ \| |/ _` | '_ \| __\___ \| __| '__/ _ \/ _` | '_ ` _ \ / _ \ '__|
			| |  | | | (_| | | | | | (_| | | | | |_ ___) | |_| | |  __/ (_| | | | | | |  __/ |   
			|_|  |_|_|\__,_|_| |_|_|\__, |_| |_|\__|____/ \__|_|  \___|\__,_|_| |_| |_|\___|_|   
					                        |___/                                              ®

			    [Installation instructions for MDS v5.9.1-37 - Lifetime]

                                        =======================                                     
                                        = =====================                                     
                                        = =========    ========                                     
                                        = =====================                                     
                                        = =========    ========                                     
                                        = =====================                                     
                     =======            = =====================                                     
                  ====     ====         = =========    ========               ========              
                ===           =======   = =====================            ====      ===            
          ======                        = =========    ========    ==== ====           ====         
     =====      =======                 = =====================                                     
                                        =     ===========    ==                                     
                                        = ============= =======                       ===           
                   ===================  =     ===========    ==               ===  ===   =====      
                  ===================== = =====================                                     
                  ===================== =     =============================                         
                  ===================== = ======== =========================                        
                  ===================== =          ==                   ====                        
                  ===================== =          ==                   ====                        
                  ===================== =    ====  ==            =================                  
                  ===================== =  ==    ====            ===   == ========                  
                      =========== ==    ====       ==            =======        ==                  
         ======   ==                  ==           ==            =================                  


<br />
<img width="1000" alt="Screenshot 2026-04-03 093752" src="https://github.com/user-attachments/assets/5b8a243f-49be-404c-b852-c00a45c20044" />

<img width="1000" alt="Screenshot 2026-04-03 095152" src="https://github.com/user-attachments/assets/76ee7bf9-969f-47fb-ac2b-3b3b930fc007" />
<br />
The fastest and most reliable passthrough / 1:n raw-relay streaming on the planet. Instant on-demand stream open even from cold sources (encoders, multicast, dvb headends) and from multiple on-demand hop setups.


## Ubuntu versions
* Tested on **Ubuntu 18/20/22/24/26**

## PHP
The installer chooses the PHP version automatically.
* On Ubuntu 20/22/24/26 PHP version **8.3.37** (CVE patches, Nov 2026)
* On Ubuntu 18 (GLIBC <= 2.29) PHP version **7.4.34** (CVE patches, Oct 2026)

## Nginx
1.30.7 (CVE patches, Nov 2026)

## FFmpeg
* v4.2 Nvidia / VA-API (Intel Quick Sync / VCN Radeon)
* v7.1 Nvidia / VA-API (Intel Quick Sync / VCN Radeon)
* v9.1 Nvidia / VA-API (Intel Quick Sync / VCN Radeon) - pre-compiled nightly build / no stats
- You can compile your own FFmpeg with stats enabled, just make sure only the stats of the last segment are written in the .progress file - ask an ai how to modify the FFmpeg source code.

The installer includes the Nvidia driver 580 to support older cards. Install the latest driver if you have newer hardware.

You may install the VA-API driver if you need to transcode on Intel/Ryzen
``` apt install -y mesa-va-drivers linux-firmware ```

Check VA-API via 
* vainfo
* intel_gpu_top
* radeontop
* nvtop

## API
You can find the complete panel/player API documentation in the left menu -> MidnightStreamer -> API

## Installation
1. Download and extract the zip file https://mega.nz/folder/nIhFlYhY#7nNP5mZexcOqg3di9vHNOQ 


2. Install the panel (Reboot your server once before running the installer to make sure the dpkg pid file is not locked, even on fresh OS installations)
	 
	```
	chmod +x ms_install_offline.sh

	./ms_install_offline.sh
	```

3. Login to the panel and make sure the server IP address is correct in the server settings (LB installations will fail if the main server does not have a reachable IP configured)

**Enjoy**

## How to update an existing panel
* Take a backup and download it
* Reinstall the panel - newer installations will overwrite old ones
* Upload the gz backup to /home/midnightstreamer/iptv_midnight_streamer/backups/
* Restore the backup from the UI
* Full Rebuild the LBs from the UI

## Security
All unauthorized attempts land on an Nginx 404 page and no headers are sent before a successful authentication, making it impossible for scanners to obtain a fingerprint from scripts or directories.

To be 100% undetectable
* Rename the stalker portal directory /c to a long random string before deploying MAGs (use symlinks for multiple portal endpoints)
* Keep the web player disabled in general settings

## Extra-Security
* Database communication between the LBs and Mariadb is encrypted by default. If you need database traffic to travel unencrypted, remove the CA file from the LBs:
```/home/midnightstreamer/iptv_midnight_streamer/ca```
* To encrypt HTTP traffic between main and LBs enable the Secure LB Connections option in general settings
* Alternatively remove the CA file from LBs, keep Secure LB Connections disabled and use a WireGuard VPN tunnel between main and LBs, however already established direct TLS/SSL connections are usually slightly faster


— LBs store copies of both the Mariadb and Nginx server certificates - certificate pinning, which prevents encrypted deep packet inspection and HTTPS interception.

To recover the access code or reset the admin password: ```/home/midnightstreamer/iptv_midnight_streamer/toolbox```

To boost performance in case of 12k+ concurrent clients on a single LB increase the Total FastCGI Services in the server settings.

This distribution is a reinstall backup for those using v5.9.1. This repository will be updated from time to time only for security purposes.

* <a href="https://github.com/MDS-Unofficial/MidnightStreamer">Github</a>

<div style="visibility: hidden">Midnight Streamer | MDS</div>
