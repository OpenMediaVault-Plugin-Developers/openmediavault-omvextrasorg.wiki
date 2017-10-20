# INSTALLATION OF OMV-EXTRAS.ORG
[OMV-Extras.org](OMV-Extras.org) is a plugin which enables you to do several things...

## INSTALLATION
### FROM OMV WEB INTERFACE (PREFERRED METHOD)

1. Download the plugin to enable this repository here:
  * [OMV 2.x (stoneburner)](openmediavault-omvextrasorg_latest_all.deb)
  * [OMV 3.x (erasmus)](openmediavault-omvextrasorg_latest_all3.deb)
  * [OMV 4.x (arrakis)](openmediavault-omvextrasorg_latest_all4.deb)
2. Go to the plugin tab in OMV's web interface.
3. Upload the file.
4. Select the newly uploaded plugin openmediavault-omvextrasorg
5. Click on Install. Refresh page.
6. Go to the plugin tab and click Check.

**- OR -**

### FROM COMMAND LINE AS ROOT

For **OMV 2.x (stoneburner)**
`wget http://omv-extras.org/openmediavault-omvextrasorg_latest_all.deb`
`dpkg -i openmediavault-omvextrasorg_latest_all.deb`
`apt-get update`
 
For **OMV 3.x (erasmus)**
`wget http://omv-extras.org/openmediavault-omvextrasorg_latest_all3.deb`
`dpkg -i openmediavault-omvextrasorg_latest_all3.deb`
`apt-get update`
 
For **OMV 4.x (arrakis)**
`wget http://omv-extras.org/openmediavault-omvextrasorg_latest_all4.deb`
`dpkg -i openmediavault-omvextrasorg_latest_all4.deb`
`apt-get update`
 
If you have dependency issues (typical with apt-transport-https), execute: apt-get -f install