#### Background
A user needed to create a new Azure virtual machine (VM) while on the go, using a tablet running the Android(or can also run Windows/Linus/Apple OS) operating system. The challenge was to find a method that would allow the user to manage Azure resources effectively from a mobile device.

#### Solution
The user decided to use **PowerShell in Azure Cloud Shell**. Azure Cloud Shell is a browser-based shell experience available directly from the Azure portal. It supports both PowerShell and Bash, providing a versatile command-line interface for managing Azure resources.

#### Steps Taken
1. **Accessing Azure Cloud Shell**:
   - The user opened a web browser on their Android tablet.
   - They navigated to the [Azure portal](https://portal.azure.com) and signed in with their Azure account.

2. **Launching Cloud Shell**:
   - Once in the Azure portal, the user clicked on the Cloud Shell icon located at the top of the portal.
   - They selected PowerShell as the preferred shell environment.

3. **Creating the Virtual Machine**:
   - In the Cloud Shell, the user executed PowerShell commands to create a new Azure VM. The commands included specifying the VM name, resource group, location, and other necessary parameters.

   Example command:
   ```powershell
   New-AzVm `
     -ResourceGroupName "myResourceGroup" `
     -Name "myVM" `
     -Location "EastUS" `
     -VirtualNetworkName "myVnet" `
     -SubnetName "mySubnet" `
     -SecurityGroupName "myNetworkSecurityGroup" `
     -PublicIpAddressName "myPublicIpAddress" `
     -OpenPorts 3389,80,443
   ```

4. **Verification**:
   - After running the commands, the user verified the creation of the VM by checking the Azure portal and ensuring the VM was listed under the specified resource group.

#### Outcome
The user successfully created a new Azure virtual machine from their Android tablet using PowerShell in Azure Cloud Shell. This method proved to be efficient and convenient, demonstrating the flexibility and accessibility of Azure Cloud Shell for managing Azure resources from any device with internet access.

#### Conclusion
This case study highlights the effectiveness of using Azure Cloud Shell for remote management of Azure resources. By leveraging the browser-based shell, users can perform complex tasks such as creating virtual machines without being limited by their device's operating system. This approach is particularly useful for IT professionals who need to manage Azure resources while on the move.
