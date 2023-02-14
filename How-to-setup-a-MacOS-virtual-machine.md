#### Please note you must have patched your VMware With <a href="https://github.com/btrhf/MacOS_Recovery_Image_VM/wiki/How-to-enable-the-MacOS-option-in-VMware" target="_blank">Unlocker by DrDonk</a> to install MacOS on VMware.

1. Click on **Create a new Virtual Machine**.

    ![](https://i.postimg.cc/qBmLFv11/1.png)

2. Select **Typical** and Click on **Next**.

    ![](https://i.postimg.cc/SxP52D6W/2.png)

3. Select **I will install the operating system later**.

    ![](https://i.postimg.cc/L6DhpZtd/3.png)

4. Select Guest Operating system **Apple Mac OS X** also select Version **MacOS 11** in my case.

    ![](https://i.postimg.cc/g2BJwFtN/4.png)

5. Select a name for the virtual machine and select the location where you want to store the virtual machine.

    ![](https://i.postimg.cc/HxmCn6m6/5.png)

6. Select Maximum Disk Size (160GB in my case) and select **Store virtual disk as a single file** option. (This won't consume 160GB from your hard drive instantly but it may build up as you use the virtual machine and install programs on it).

    ![](https://i.postimg.cc/jjzGpyfP/6.png)

7. Click on **Finish**.

    ![](https://i.postimg.cc/DzKNPmNZ/7.png)

8. Click on **Edit virtual machine settings**.

    ![](https://i.postimg.cc/vZ7hMhPY/8.png)

9. Set **Memory size to 8GB** and set **Number of cores per processor to 4**.

    ![](https://i.postimg.cc/c1KVZqfd/9.png)
    
    ![](https://i.postimg.cc/C18HP4fp/10.png)

10. Click on **Add**

    ![](https://i.postimg.cc/9QvD8HPz/11.png)

11. Select **hard disk** and click **next**.
    
    ![](https://i.postimg.cc/8zH1W8yq/12.png)

12. Select **SATA** if you are using a hard disk to store the virtual machine and select **NVMe** if you use an SSD.

    ![](https://i.postimg.cc/FRJ5TwZF/13.png)

13. Select **use an existing virtual disk** and click on **Next**.

    ![](https://i.postimg.cc/mkbjPHtx/14.png)

14. Click on **Browse** -> select the newly downloaded vmdk file and click on **Finish**.

    ![](https://i.postimg.cc/2SBQ8w2b/15.png)
    
    ![](https://i.postimg.cc/cH1tYMMc/16.png)
    
    ![](https://i.postimg.cc/59RQYzHw/17.png)

15. Click on **Keep Existing Format** and click on **Ok**.

    ![](https://i.postimg.cc/kXWKNMR1/18.png)

16. On the left side of the window right-click on Virtual Machine Name and select **open VM directory**.

    ![](https://i.postimg.cc/d1TLqn8H/19.png)
    
    ![](https://i.postimg.cc/1Xh446B9/20.png)

17. Right-click on vmx file and **Open With** any text editor (Notepad++ in my case).

    ![](https://i.postimg.cc/prfrjTcK/21.png)

18. Also open the text file generated from my script and copy all its contents.

    ![](https://i.postimg.cc/v8fckq8D/22.png)

19. Paste all the contents at the end of the vmx file.
    
    ![](https://i.postimg.cc/SN4Jh6jd/22-1.png)

20. Also edit the following line in vmx file.

    Old 
    ```plaintext
    ethernet0.virtualDev = "e1000e"
    ```

    New
    ```plaintext
    ethernet0.virtualDev = "vmxnet3"
    ```

21. Now click on **Power on this virtual machine** and click **Yes** if any dialog box appears.

    ![](https://i.postimg.cc/pd3L18gD/24.png)

22. Select language and click on the arrow.
    
    ![](https://i.postimg.cc/MH5xxjr3/26.png)

23. Select **Disk utility** and click on **continue**.

    ![](https://i.postimg.cc/yxLq2Ckw/27.png)

24. On left select **VMware Virtual SATA...** or **NVMe...** and click on erase on top right corner.

    ![](https://i.postimg.cc/X7v6dqP3/28.png)

25. Set your desired name and click on **erase** and after it is erase click on **done**.

    ![](https://i.postimg.cc/P5Bgg45r/29.png)

26. click on **red button** in the top left corner to close the disk utility.

27. Select **Reinstall MacOS...** and click on **continue**.

    ![](https://i.postimg.cc/GthVFgqz/32.png)

28. Click on **Continue**.

29. Click on **Agree** and click on **Agree** when prompted again.

    ![](https://i.postimg.cc/zXv43MLG/35.png)

30. Select the Hard Disk we erased right now.

    ![](https://i.postimg.cc/RZn8LHLr/36.png)

31. It will take a while to download and install MacOS into the VM depending on your internet speed. It will download around 20 to 24 GB of data.

32. After installation, select your country or region from the list and click on **Continue**.

    ![](https://i.postimg.cc/HLwhf1NB/38.png)

33. Click on **Continue**.

    ![](https://i.postimg.cc/B6JV3w9s/39.png)

34. Click on **Not Now**.

    ![](https://i.postimg.cc/k4whgFqS/40.png)

35. Click on **Continue**.

    ![](https://i.postimg.cc/qq5b8JtM/41.png)

36. Click on **Not Now** in bottom left corner.

    ![](https://i.postimg.cc/26572pNq/42.png)

37. Click on **Set Up Later** in bottom left corner and click on **Skip** when prompted.

    ![](https://i.postimg.cc/J7fd4nWP/43.png)

38. Click on **Agree** and click on **Agree** again when prompted.

    ![](https://i.postimg.cc/nhR4rRDp/46.png)

39. Set your **Full Name**, **Account name**, **Password** and **Hint**.

    ![](https://i.postimg.cc/ZqWrd883/47.png)

40. Click on **Customize Settings**.

    ![](https://i.postimg.cc/CK9bHR72/48.png)

41. Deselect the **Enable Location Services on this Mac** option.
    
    ![](https://i.postimg.cc/4ygtqjrb/49.png)

42. Click on **Don't Use** when prompted.
    
    ![](https://i.postimg.cc/XNf9d7C2/50.png)

43. Select your timezone from the list and click on **Continue**.

44. Deselect all the options and click on **Continue**.

    ![](https://i.postimg.cc/zGBhsCPM/52.png)

45. Click on **Sign Up Later** in the bottom left corner.
    
    ![](https://i.postimg.cc/4xScsYD3/53.png)

46. Deselect **Disable Ask Siri** option.
    
    ![](https://i.postimg.cc/vBWxr3c1/54.png)

47. Select **Light**, **Dark** or **Auto** theme and click on **Continue**.
    
    ![](https://i.postimg.cc/fWf0k2Gp/55.png)

48. MacOS installation is complete now you can use the Mac as it is but the experience might not be very smooth and it only has 8MB of GPU VRAM. Follow the link below to See how you can increase VRAM size to 128MB.