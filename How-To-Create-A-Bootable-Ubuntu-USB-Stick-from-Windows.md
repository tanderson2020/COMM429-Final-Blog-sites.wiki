# How To Create A Bootable Ubuntu USB Stick from Windows

This article will help guide you on how you can test out ubuntu without having to touch your PC configuration. From this tutorial it will be possible to install or upgrade ubuntu or even boot into ubuntu on a borrowed machine or from an internet cafe.

## Requirements

_A 4GB or larger USB stick/flash drive_ Microsoft Windows XP or later _[Rufus](https://rufus.ie/), which is a free USB stick writing tool_ [Ubuntu ISO file](https://ubuntu.com/download/desktop/thank-you?version=20.04&architecture=amd64)

## USB Selection

Perform the following to configure your USB device in Rufus:

1.  Launch Rufus
2.  Insert your USB stick
3.  Rufus will update to set the device within the Device field
4.  If the Device selected is incorrect (perhaps you have multiple USB storage devices), select the correct one from the device field’s drop-down menu

## Boot selection and Partition scheme

Now choose the Boot selection. Choices will be _Non bootable_ and _FreeDOS_. Since you are creating a bootable Ubuntu device select **FreeDOS**.

## Select the Ubuntu ISO file

To select the Ubuntu ISO file you downloaded previously, click the **SELECT** to the right of “Boot selection”. If this is the only ISO file present in the Downloads folder you will only see one file listed.

Select the appropriate ISO file and click on **Open**.

## Write the ISO

The _Volume label_ will be updated to reflect the ISO selected.

Leave all other parameters with their default values and click **START** to initiate the writing process.

## Additional Downloads

You may be alerted that Rufus requires additional files to complete writing the ISO. If this dialog box appears, select **Yes** to continue.

## Write Warnings

1.  You will then be alerted that Rufus has detected that the Ubuntu ISO is an _ISOHybrid image_. This means the same image file can be used as the source for both a DVD and a USB stick without requiring conversion.

2.  Keep Write in ISO Image mode selected and click on **OK** to continue.

3.  Rufus will also warn you that all data on your selected USB device is about to be destroyed. This is a good moment to double check you’ve selected the correct device before clicking **OK** when you’re confident you have.

## Writing the ISO

Now the ISO will be on the USB stick and the writing process should take roughly 10 minutes

## Finished!

When the writing process is complete, the Status bar will be green filled and the word **READY** will appear in the center. Select **CLOSE** to complete the writing process.

Congratulations! You now have Ubuntu on your USB stick.