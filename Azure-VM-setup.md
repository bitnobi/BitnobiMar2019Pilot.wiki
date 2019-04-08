Here are the steps and parameters used to create an Azure VM for deploying Bitnobi during April, 2019.

### 1. Start:
* log into https://portal.azure.com with your Azure account
* navigate to: `Home > Virtual machines` and press the `Add` button

### 2. Basics
in the **Basics** section enter the following:
```
Subscription: Free trial
Resource group: Bitnobi-test
VM name: bitnobi-1
Region: East US
Image: Ubuntu Server 18.04 LTS
Size: Standard (2 vcpu, 8 GB RAM)

Admin account:
Username: bitnobi
Password: <your password>

Inbound port rules:
SSH(22)  - to allow remotely connecting to the VM once it is started
```

### 3. Storage
in the **Storage** section enter the following:
```
Create a new disk
Disk type: Standard HDD
Name: bitnobi-1_DataDisk_0
Size (GiB): 30
Source type: None (empty disk)
```

