# Adding dgby-overlay to Layman ##
  This is a guide on adding my overlay to your Layman, you can skip the first step if you already have Layman installed.  

---

### 1. Layman Setup ##
  Setup layman according to http://wiki.gentoo.org/wiki/Layman  

### 2. Adding dgby-overlay to Layman ##
  You simply need to download the overlays.xml file to /etc/layman/overlays.  
  ```sudo wget -o /etc/layman/overlays/dgby-overlay.xml https://github.com/JohnPeel/dgby-overlay/raw/master/overlays.xml```  
  
### 3. Enabling the overlay ##
  ```sudo layman -a dgby-overlay```  
