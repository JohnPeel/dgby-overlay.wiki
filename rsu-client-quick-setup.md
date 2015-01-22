
If you haven't installed layman:
```
emerge -va layman
echo "source /var/lib/layman/make.conf" >> /etc/portage/make.conf
```  
  
Adding dgby-overlay to Layman
```
wget -O /etc/layman/overlays/dgby-overlay.xml https://github.com/JohnPeel/dgby-overlay/raw/master/overlays.xml
layman -a dgby-overlay
```  
  
Installing rsu-client
```
emerge -va unix-runescape-client
```