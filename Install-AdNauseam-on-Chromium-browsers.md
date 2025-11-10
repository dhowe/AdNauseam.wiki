[Google has banned AdNauseam](https://adnauseam.io/free-adnauseam.html) from its web store, forcing it to be side-loaded. More recently Google has disabled support for Manifest V2 browser extensions — including AdNauseam. For those who insist on continuing to use it, it will need to be started manually as follows (adjusting your path as needed):

**Mac**
```
$ open -a /Applications/Google\ Chrome.app --args --disable-features=ExtensionManifestV2Unsupported
```

**Linux**
```
$ /usr/bin/google-chrome --disable-features=ExtensionManifestV2Unsupported
```

**Windows**
```
start "C:\Program Files\Google\Chrome\Application\chrome.exe" --disable-features=ExtensionManifestV2Unsupported
```

<br><br>*Note that the above workarounds are TEMPORARY and likely to be removed by Google at any time. We strongly recommend switching to a browser that respects privacy and user freedom, such as Firefox or Brave. [See the browsers that AdNauseam is fully compatible with](https://github.com/dhowe/AdNauseam/wiki/FAQ#what-browsers-does-adnauseam-work-with)*. 

## Install AdNauseam

**Attention: As of 2022, desktop chromium-based browsers no longer extensions to be installed with the `.crx` file, only via the "load unpacked" folder method explained below.**

#### Manual Install in Developer Mode

1. Download the latest [adnauseam.chromium.zip](https://github.com/dhowe/AdNauseam/releases/latest/download/adnauseam.chromium.zip) file from [releases](https://github.com/dhowe/AdNauseam/releases/latest) 
2. Extract the zip file to a folder where it can remain after install  

&nbsp; &nbsp; &nbsp; _Warning: Do not delete this folder after install or the extension will be disabled_

3. In the Chrome menu, click Windows > Extensions or type chrome://extensions/ in the address bar  
4. Make sure the 'Developer Mode' checkbox is ticked
5. Click 'Load unpacked extension' and go to the folder from step 1. Make sure you select the folder called 'adnauseam.chromium' (without a version number)
6. If you have previously exported your ads, you can now [import](#retrieve-your-saved-data) them

<br>

*&nbsp;Note that each time you restart Chrome you may be prompted to ``Disable Developer Mode Extensions``. &nbsp; Hit ``Cancel`` and continue.<br/>  
![image](https://cloud.githubusercontent.com/assets/27123/21674871/5041d6c6-d338-11e6-9112-9dcebb5553e6.png)

This is annoying, as Google intends, however there is a workaround for advanced users on [Windows](https://github.com/dhowe/AdNauseam/wiki/Install-AdNauseam-in-Chrome-on-Windows) and [MacOS](https://github.com/dhowe/AdNauseam/wiki/Install-AdNauseam-in-Chrome-on-MacOS). Unfortunately we don't know of workarounds (as yet) for other platforms.


## Manually Updating AdNauseam on Chromium

To update AdNauseam manually while keeping your data:

1. [Backup your data](#backup-your-data) (optional, but recommended)

2. Locate the existing install folder:

   * Go to `chrome://extensions/` (or `brave://extensions/` in Brave, etc.)
   * Click **Details** under AdNauseam
   * Check the **Source** field for the folder location

   ![Screenshot 2025-05-12 at 22 18 48](https://github.com/user-attachments/assets/ce55d39c-b47d-43b0-95d2-7df9c7ecdb43)

3. Download the latest [adnauseam.chromium.zip](https://github.com/dhowe/AdNauseam/releases/latest/download/adnauseam.chromium.zip)

4. Unzip the file and **overwrite** the existing `adnauseam.chromium` folder with the new version

5. Return to `chrome://extensions/` and click **Reload** on AdNauseam

---

### Reimporting Your Saved Data (Optional)

> ⚠️ If the folder was correctly replaced, all your data (ads, settings) will remain intact — **no need to reimport your data again**.

1. Open AdNauseam settings
2. Scroll to the bottom and click **Import Ads**
3. Select your previously exported `.json` backup
4. Your saved ads will be restored

![Screenshot 2025-05-12 at 22 19 03](https://github.com/user-attachments/assets/04eb6081-a02d-4016-8d37-2711f8996e4a)

---

## Backup your data

_If you're a new AdNauseam user, or don't need your saved ads, jump to [Installation](#install-adnauseam)_

1. Click on the AdNauseam icon in the toolbar
2. Then click the ``View Ad Vault`` button
3. Then click ``EXPORT`` at bottom-right

## Retrieve your saved data

1. After you have AdNauseam up and running again, go back to the AdNauseam settings page
1. Scroll all the way down again and click ''Import Ads''
1. Choose your backup
1. You're all set

<br>

## Using AdNauseam on other browsers

If __Google has lost your trust__, as it has ours, you might want to move to a browser that is not as intrusive and controlling. You have a number of options including:

* Go back to [Firefox](https://getfirefox.com), or a derivative like [WaterFox](https://www.waterfoxproject.org/)
* Try one of the many non-Google versions of Chromium, such as:
    * [Brave](https://brave.com/)
    * [Ungoogled Chromium](https://github.com/ungoogled-software/ungoogled-chromium)
    * [Comodo Dragon](https://www.comodo.com/home/browsers-toolbars/browser.php)
    * [Vivaldi](http://www.vivaldi.com/)
    * [Centbrowser](https://www.centbrowser.com/)

## Optimal configuration for Ad Collection on Brave

Brave blocks Ads by default and trackers, so if you want to optimise its configuration in order to have the most amount of ads collected and clicked, change the "tracking and ads blocking" to "Disabled". AdNauseam will still continue to be blocking trackers and hiding ads, but clicking and collecting the most of them as intended by the extension.
     
<img width="1086" alt="Screenshot 2023-02-21 at 02 49 08" src="https://user-images.githubusercontent.com/4967860/220227228-a8176dae-1b80-4d1e-8250-0bf41acecbcc.png">

<br>
