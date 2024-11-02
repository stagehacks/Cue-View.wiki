# Using ETC EOS with Cue View

**Cue View Requires Third Party OSC.**
If your version of EOS is earlier than v3.1 you will need to update EOS. Learn how on the [ETC Website](https://www.etcconnect.com/Products/Consoles/Eos-Consoles/).

To see EOS cue lists in Cue View, you must first ensure your EOS system has the correct settings. You will need to identify your version of EOS first. You can do so by clearing your command line and pressing **[About]**. Your CIA will display a range of specifications of your software, including the EOS version number.
You will also want to note down the IP Address of your Console.
![The About screen in EOS with the version number identified.](https://github.com/user-attachments/assets/337673c8-7d81-4048-be4f-64d1a8351706)

## Working with EOS v3.2 and Later
Open your EOS settings to ensure that **Third Party OSC** is enabled.
1. Open the [CIA, or Central Information Area, on your primary display](https://support.etcconnect.com/ETC/Consoles/Eos_Family/Software_and_Programming/How_to_change_which_monitor_the_CIA_(Central_Information_Area)_is_displayed_on_Eos_Family_consoles%3F) and navigate to **Setup --> Device Settings**
![EOS Nomad View with the CIA Open.](https://github.com/user-attachments/assets/e59ca194-c43f-4e5f-87ef-bfc485f052ef)

2. Navigate to **Network** on in the left-hand column, and scroll down until you reach **Third Party OSC**.
![The device --> Network settings in EOS](https://github.com/user-attachments/assets/f26ec0a1-0964-48ee-ac30-7f05692896ff)

3. Enable **Third Party OSC** on the network you intend to run Cue View On. You can enable it on multiple networks if required.

You are now ready to set up Cue View.

## Working with EOS v3.1 and Earlier.
ETC EOS version 3.1 has been superseded. You are recommended to updates as soon as possible.

1. Exit to the Shell, and navigate to **Network**.
2. Enable TCP OSC. The TCP format should be **TCP Format for OSC 1.1 (SLIP)**.
3. Enable Third Party OSC. If **Third Party OSC** is not available, EOS must be updated to 3.1 or newer.
4. Exit from the Shell and launch EOS.
5. Open the CIA by pressing **[Display]**. Navigate to **System Settings --> Show Control --> OSC**
6. Enable OSC RX and OSC TX. All other fields may be left to defaults or blank.

_If a custom port is desired, you can specify it under **OSC TCP Server Ports**._

You are now ready to set up Cue View.

# Setting up Cue View
You will need the IP address of your console (can be the primary or backup or client).
1. Create a new EOS device by selecting the **+** icon in the sidebar.
2. Enter any name to identify your new device.
3. Enter the IP address for your console. Enter the port as 3037, unless you have set a custom one on EOS.
![Adding a new device in Cue View.](https://github.com/user-attachments/assets/dde91c45-c30a-4ff6-ba31-7d747c643f29)


4. Optionally, you can add a specific cue list to monitor. By default, all cue lists will be displayed. For example, to show the defult of list 1/ on EOS, simply enter 1.
