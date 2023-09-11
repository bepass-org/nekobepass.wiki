# Nekobepass Installation and Usage Guide

## Installation

To use Nekobepass, follow these steps:

1. **Install Nekobox**: 
   - Visit the Nekobox GitHub repository at [https://github.com/MatsuriDayo/NekoBoxForAndroid](https://github.com/MatsuriDayo/NekoBoxForAndroid).
   - Install Nekobox on your Android device following the instructions provided in the repository.

2. **Get Nekobepass**:
   - Visit the Nekobepass GitHub project page at [https://github.com/uoosef/nekobepass](https://github.com/uoosef/nekobepass).
   - Navigate to the "Release" section.

3. **Download the Latest Release**:
   - Download the latest release of Nekobepass that matches your Android device's architecture.

4. **Install Nekobepass**:
   - Once downloaded, install Nekobepass on your Android device.

## Usage

After installing Nekobepass, follow these steps to configure and use it with Nekobox:

1. **Enable Bepass in Nekobox**:
   - Launch Nekobox on your Android device.
   - Access the settings by tapping on the hamburger menu (three horizontal lines).

2. **Enable Bepass Plugin**:
   - In the settings menu, navigate to "Advanced plugin" and enable the "Bepass" plugin.

3. **Configure Bepass**:
   - Return to the main page of Nekobox.
   - Tap the "Add" icon (a paper with a plus sign) to create a new configuration.

4. **Select Bepass**:
   - Choose the "Advanced plugin" option.

5. **Configure Bepass Settings**:
   - Select "Bepass" as the plugin.

6. **Create Your Configuration**:
   - Customize your Bepass configuration based on your internet connection and preferences.

   - **DOH or SDNS Address**: Use an address compatible with your internet connection or leave it at the default.

   - **Enable Worker**: Turn on this option.

   - **Worker Address**: Adjust the worker address with your own Cloudflare Worker address. You can use the [Bepass Cloudflare Worker](https://github.com/uoosef/bepass-worker) project as a reference for setting up your worker.

   - **Worker Clean IP:Port**: Optionally, change the IP and port for worker clean IP scanning (please note that this feature is a work in progress).

For more details and advanced configuration options, refer to the [Config Options](link-to-config-options) section in the GitHub Wiki.

Please note that Nekobepass is an experimental project, and its usage comes with certain risks. Use it responsibly and at your own discretion.

**Hint:** Setting up your Cloudflare Worker manually using the [Bepass Cloudflare Worker project](https://github.com/uoosef/bepass-worker) is recommended for better control and customization.
