To add a user to a device that is already enrolled in Microsoft Intune as device-only, follow these steps:

Go to the Intune portal and sign in with your administrator account.

In the Intune portal, go to Devices > All Devices.

Find the device that you want to add a user to, and select it.

In the device details page, click Edit.

Under User affinity, select User from the dropdown menu.

Enter the email address of the user that you want to associate with the device.

Click Save to apply the changes.

The device will now be associated with the specified user. You can view the user association by going to Devices > All Devices and selecting the device. The user's email address should now be listed under User affinity.

Note that this process will only work if the device is enrolled in Intune as a company-owned device with no user affinity. If the device is enrolled as a personal device or as a company-owned device with user affinity, you will not be able to change the user association.

If you want to remove the user association from the device, simply repeat the process and select No user affinity from the dropdown menu under User affinity. This will remove the user association and the device will be enrolled as device-only again.