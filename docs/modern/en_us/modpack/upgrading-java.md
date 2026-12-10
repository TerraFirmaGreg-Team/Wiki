---
title: Upgrading Your Instance's Java Version
order: 3
---
<style scoped>
/* center figures */
figure {
  text-align: center;
  margin: 1.5rem auto;
}

/* center figure captions */
figcaption {
  text-align: center;
  font-size: 0.9em;
  color: var(--vp-c-text-2); /* VitePress secondary text color */
  margin-top: 0.5rem;
}

/* center image within figure */
figure img {
  margin: 0 auto;
}
</style>

# Upgrading Java

::: warning NOTE
Using ZGC WILL make it so that AllTheLeaks will send warnings in chat that your game has memory leaks. It does not. ZGC does not run the garbage collector as frequently as G1, so your default memory utilization will be higher. **This does not mean that your performance will be worse**. In fact, it will almost definitely be better. If you do not want to use ZGC, do not include the Java arguments included in this guide. Java 21 will still perform better than Java 17.
:::

## Prism

::: details TLDR
1. Download the latest version of Adoptium Eclipse Temurin JRE 21 through Prism Launcher's **Install Java Wizard** or by downloading it from [Adoptium's website.](https://adoptium.net/temurin/releases?version=21&os=any&arch=any) Set its path as your instance's Java executable.
2. Enable "Skip Java Compatibility Checks".
3. Copy these into your Java arguments:
  ```
  -XX:+UseZGC
  -XX:+ZGenerational
  ```
4. You're good to go!
:::

1. Open your instance's **Edit** window and navigate to the **Settings** tab.
2. In the **Settings** Tab, click on the **Java** subtab.
3. In the "Java Installation" section, click on the "Open Java Downloader" button.


<figure>
  <img src="https://raw.githubusercontent.com/TerraFirmaGreg-Team/.github/2ba9f7033bc7e9c117df6ac008e1d8de2bc7ccdf/wiki/en_us/modpack/the-jvm-and-tfg/instance_java_settings_screen.png" alt="placeholder">
  <figcaption>If you already have a newer Java version installed, you can also set it as your Java executable here.</figcaption>
</figure>

4. At the bottom of the Install Java Wizard, uncheck the "Recommended" checkbox. This allows us to download Java versions that are not officially supported by our Minecraft install.

5. Click on **Adoptium** in the leftmost column, then **Java 21** in the Major Version column, then select the latest version of **Eclipse Temurin JRE 21**, which will be at the very top of the rightmost column.

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/install_java_wizard.png?raw=true" alt="placeholder">
  <figcaption>You're free to use any runtime you'd like, but this is what the TFG team recommends.</figcaption>
</figure>

6. Once the runtime is finished downloading, Prism will automatically close the Java Install Wizard and return you back to your instance's Edit window. In "Java Installation", click the "Detect" button underneath the "Java Executable" text field.

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/instance_java_detect.png?raw=true" alt="placeholder">
  <figcaption>If you already know the path to your new Java executable, you can paste it into the text field as well.</figcaption>
</figure>

7. Select the Java version you just downloaded. In my case, I downloaded **Java 21.0.12.8**, so I will select Version **21.0.12**. Click "OK".

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/select_java_version.png?raw=true" alt="placeholder">
  <figcaption>Generally it's best to choose the latest version available.</figcaption>
</figure>

8. Check "Skip Java compatibility checks", check "Java Arguments" and paste these commands into the arguments field:
```
-XX:+UseZGC
-XX:+ZGenerational
```
Lastly, click "Test Settings" to confirm that everything is working correctly. If you see a test success window, then congratulations! You've successfully upgraded your game's Java version.

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/skip_checks_args_test.png?raw=true" alt="placeholder">
  <figcaption>If the check fails, re-read this guide. You likely made a mistake somewhere.</figcaption>
</figure>

## CurseForge

If you'd like to contribute a guide for CurseForge, reach out on Discord! We'd love to have your contribution!
