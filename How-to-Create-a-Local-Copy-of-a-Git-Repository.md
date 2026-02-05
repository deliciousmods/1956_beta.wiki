This guide is created for use with [Github Desktop](https://desktop.github.com/download/), Windows, and the Steam version of Hearts of Iron IV with the default launcher. Most steps will work regardless of your configuration, but keep in mind if you want to do something different: most of our team uses this configuration. It would be much more difficult to troubleshoot certain issues if you're not.

**Creating a Local Copy of the Mod**
* Launch the Hearts of Iron IV launcher. Then click **Mod Library**, then **UPLOAD MOD**, then **CREATE A MOD**.
* For **Name**, make it **The Road to 56 [Beta]** to match the mods name. **Version** can be made anything. For **Directory**, make it **mod/1956_beta**. For **Tags**, just select **Utilities** or any other combination of tags.
* Click **CREATE MOD**, then click on **Playsets**, and add the new **1956_beta** to your playset. Then hover your mouse over the newly created mod, click the three dots on the right, then click on it, and **Show in Folder**. Finally, delete the **1956_beta** folder.

**Installing Github Desktop:**
* For Windows and MacOS use, download and install Github Desktop using the link [here](https://desktop.github.com/download/). For Linux users, there is a community-made port that can be downloaded [here](https://github.com/shiftkey/desktop).
* Once Github Desktop is open, click on **File** in the top left, **Clone Repository**, and then 'URL'.
* For **URL or username/repository**, copy-paste https://github.com/deliciousmods/1956_beta into it.
* For **Local path**, click **Choose**. Navigate to **Documents**, then **Paradox Interactive**, then **Hearts of Iron IV**, and then, **Mod**.
* Click **Clone**, and then Github Desktop will download the entire repository onto your desktop, which may take some time.
* For the final step, right-click **Current Repository** in Github Desktop, then **Show in Explorer**. Open **descriptor.mod**. With that still open, go back one folder to **Mod**, and open **1956_beta.mod**. Then, inside **1956_beta.mod**, change the numbers inside the **version = ""** and **supported_version = ""** lines to be identical to the **version = ""** line in **descriptor.mod**.
* If everything here was done correctly, you should have a bootable local copy of the mod that is linked to the Github branch you currently have loaded.

**Other things to know:**
* The Github Desktop version may or may not update automatically. You can check for updates from us manually by clicking the **Fetch Origin** near the top-right and then **Pull Origin** if the option appears.
* During some parts of the month, Github Desktop will be more up-to-date with development compared to other platforms. When this happens, you can only play with others using this method until we next update the Steam version.
* If you wish to try some of our work-in-progress content, you can do so by clicking **Current branch** and searching through them for whatever interests you. Note that many of these branches aren't designed to be playable just yet.
* If you wish to contribute to Road to 56, everyone is welcome to do so by clicking on **Current branch** and then **New branch**. Once you are done with your changes, Github Desktop will prompt you to **Create Pull Request**. Once you publish one, we will review it through [the following process](https://github.com/deliciousmods/1956_beta/wiki/PR-review-process). Keep in mind that we will likely request changes in one way or another to match our vanilla-like style, so please be patient while we work through things with you.