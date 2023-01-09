Welcome to the Intune_Device_Enrollment_Nouser wiki!


Enrolling a Device-Only in Microsoft Intune
Microsoft Intune allows you to enroll devices that are not associated with a specific user, such as shared devices or kiosks. These devices are enrolled in Intune as device-only, and do not have a user account associated with them.

Prerequisites
Before you can enroll a device-only in Intune, you will need to make sure you have the following:

A Microsoft account with administrator permissions in Intune.
The Microsoft Graph PowerShell module installed. You can install it by running the following command: Install-Module -Name Microsoft.Graph.Intune.
The device that you want to enroll, with the device's serial number available.
Enrolling the Device
To enroll a device-only in Intune, follow these steps:

Connect to the Intune Graph API using the Connect-MSGraph cmdlet.

Get the device serial number. You can prompt the user for the serial number using the Read-Host cmdlet, like this:


`$serialNumber = Read-Host -Prompt "Enter the device serial number"`
Create the device object and set the serial number and enrollment type. The enrollment type should be CompanyOwnedNoUserAffinity. You can do this using the following code:

`$device = New-Object -TypeName Microsoft.Graph.Device`
`$device.SerialNumber = $serialNumber`
`$device.EnrollmentType = "CompanyOwnedNoUserAffinity"`
Enroll the device in Intune using the Invoke-MSGraphRequest cmdlet, like this:

`$enrollmentResult = Invoke-MSGraphRequest -HttpMethod POST -Url "/devices" -Body $device`
`Check the enrollment status. If the enrollment was successful, the Status property of the $enrollmentResult object will be success. If there was an error, the Status property will be error and the ErrorCode and Message properties will contain more information about the error. You can check the enrollment status using the following code:`

`if ($enrollmentResult.Status -eq "success") {`
    `Write-Output "Device enrolled successfully"`
`} else {`
    `Write-Output "Error enrolling device: $($enrollmentResult.ErrorCode) - $($enrollmentResult.Message)"`
`}`


There are several reasons why you might want to enroll a device in Microsoft Intune with no user attached:

Shared devices: If you have devices that are shared by multiple users, such as conference room devices or kiosks, you can enroll these devices in Intune as device-only. This will allow you to manage the devices and apply policies and settings to them, without having to create a user account for each device.

Enhanced security: Enrolling devices as device-only can provide an extra layer of security. Since the device is not tied to a specific user account, it is more difficult for an attacker to compromise the device and access sensitive data.

Simplified management: Enrolling devices as device-only can simplify device management. Since the devices are not tied to specific users, you don't have to worry about managing user accounts or mapping devices to specific users.

Device tracking: Enrolling devices as device-only can make it easier to track the status and compliance of the devices. You can use Intune to monitor the health and compliance of the devices, and take action if any issues are detected.

Overall, enrolling devices as device-only in Intune can provide a number of benefits, including enhanced security, simplified management, and improved device tracking.