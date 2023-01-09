Bulk Enrolling Devices in Microsoft Intune
Microsoft Intune allows you to enroll devices that are not associated with a specific user, such as shared devices or kiosks. These devices are enrolled in Intune as device-only, and do not have a user account associated with them.

You can use a PowerShell script to bulk enroll devices in Intune as device-only. This can be useful if you have a large number of devices that you want to enroll, as it can save time and effort compared to enrolling the devices one by one.

Prerequisites
Before you can bulk enroll devices in Intune, you will need to make sure you have the following:

A Microsoft account with administrator permissions in Intune.
The Microsoft Graph PowerShell module installed. You can install it by running the following command: Install-Module -Name Microsoft.Graph.Intune.
A CSV file containing the list of device serial numbers and other information. The CSV file should have a header row with the following columns: SerialNumber, EnrollmentType, and UserAffinity.
Enrolling the Devices
To bulk enroll devices in Intune, follow these steps:

Connect to the Intune Graph API using the Connect-MSGraph cmdlet.

Import the CSV file containing the list of devices using the Import-Csv cmdlet, like this:

Copy code
$devices = Import-Csv -Path "C:\devices.csv"
Iterate over the list of devices, and enroll each device one by one. For each device, create a device object, set the serial number and enrollment type, and enroll the device in Intune using the Invoke-MSGraphRequest cmdlet, like this:
Copy code
foreach ($device in $devices) {
    # Create the device object
    $intuneDevice = New-Object -TypeName Microsoft.Graph.Device
    $intuneDevice.SerialNumber = $device.SerialNumber
    $intuneDevice.EnrollmentType = $device.EnrollmentType

    # Enroll the device in Intune
    $enrollmentResult = Invoke-MSGraphRequest -HttpMethod POST -Url "/devices" -Body $intuneDevice
Check the enrollment status. If the enrollment was successful, the Status property of the $enrollmentResult object will be success. If there was an error, the Status property will be error and the ErrorCode and Message properties will contain more information about the error. You can check the enrollment status using the following code:
Copy code
if ($enrollmentResult.Status -eq "success") {
    Write-Output "Device enrolled successfully"
} else {
    Write-Output "Error enrolling device: $($enrollmentResult.ErrorCode) - $($enrollmentResult.Message)"
}
Repeat the process for each device in the list. When you have finished enrolling all of the devices, the script will be complete.