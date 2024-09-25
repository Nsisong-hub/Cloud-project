# SSH Agent Forwarding with PUTTY
 
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/qrjdrbistpsob5hf22jf.png)

## Introduction
Amazon VPC is a logically isolated virtual network environment in AWS where you can launch and manage AWS resources such as EC2 instances. 

Both the Virtual Private Cloud (VPC) and a bastion host, also known as a jump box, are interrelated components in AWS that work together to securely provide access to resources in a private network.

This guide will work you through the process of creating VPC, launching instances with a Bastion Host on a public subnet, and securely accessing private subnet resources via the Bastion Host using SSH Agent Forwarding with PuTTY.

## Prerequisites
Bastion Host: This is simply a server that is accessible from the public internet and can be used to access instances in a private subnet.

**Private Host**: The instance in the private subnet that you want to connect to.

**SSH Key**: Ensure you have an SSH key pair for authentication.

**PuTTY:** Your windows client, ensure that it is installed.

## Step 1: Log in to your AWS account


- Open your web browser and navigate the AWS Management Console.


- Enter your login details and sign into your account.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/y4p6a6vn4h7pbdd4oral.png)

## Step 2: Create VPC

- In the AWS console, navigate the search bar and type VPC.
 

- Select and click VPC from the drop-down menu.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5xwm6y64om9lof5rtchc.png)

- A redirection occurred and you are now in your VPC dashboard.

- Click on the yellow Create VPC button to create VPC.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/fj50x9xitpbw2zoorfuz.png)

- Click on VPC only to manually configure the VPC settings. 

- Provide a descriptive name to your VPC.

- Select IPV4 CIDR block manual input.

- Configure IPV4 CIDR.

- Note, VPC CIDR block sizes must be between /16 and /28 as approved by AWS.
![VPC Settings](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/n9itz1uxia2vktzvlsqb.png)

- Select No IPV6 CIDR block.

- Review the VPC settings and click the yellow Create VPC button.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/0hbl4andmihtz74kh64x.png)

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/gjh1fjb44eivfji4stpl.png)

- Yes! there you go, you have successfully Created VPC

- You can also click Your VPCs option to view it from the Dashboard.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/c11xx02v3xgp1ekoa28q.png)

## Step 3: Create an internet Gateway

- On the VPC Dashboard, select internet gateways

- Navigate the top-right corner and click the yellow Create internet gateway button.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9ccdolcw3phyyleyiu5u.png)

- Provide a descriptive name for your internet gateway.

- Navigate downward and click the Create internet gateway yellow button.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/osmbnmr06j0qu9mwmal0.png)

- Yes! there you go again, you have successfully created an internet gateway

- But wait first! before you get over excited and rush to the next step, do this...

- Attach the internet gateway to your VPC by clicking Attach to a VPC at the top-right corner
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/6zvmgq9ypshunnj4xoch.png)

- You will be redirected, click on the empty box and select your VPC.

- Navigate downward and click on the Attach internet gateway yellow button.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/63xpylfil2nr6p0yy5qt.png)

- Yes! You have successfully attached an internet gateway to your VPC.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ka3s70ief5gxy0nmyvn7.png)

## Step 4: Create Subnets
**1. Create a Public Subnet**

- On the VPC Dashboard, click the subnets option.

- Navigate and click the create subnet yellow button.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/u70w8aqt5o282e2v1bwa.png)

- Click the drop-down arrow and select your VPC ID.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/41lptwew48avkgrvyihi.png)

- Configure the Subnet settings.

- Provide a descriptive name to your subnet.

- Click the drop-down arrow and choose availability zone for your subnet.

- Click the drop-down arrow and choose your IPV4 VPC CIDR block.

- Configure your IPV4 subnet CIDR block.

- Note, the IPV4 subnet CIDR block that you are configuring must be a sub-network of your VPC CIDR block.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/3pdei9jodi3x6bpuvrgw.png)


**2. Create a Private Subnet**

- Navigate downward and click on Add new subnet.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/lkj01ymjax21j76cdz2m.png)

- Again, configure the subnet settings.

- Provide a descriptive name to your subnet.

- Click the drop-down arrow and choose availability zone for your subnet.

- Click the drop-down arrow and choose your IPV4 VPC CIDR block.

- Again, configure another IPV4 subnet CIDR block.

- Review both your Public subnet and Private subnet configuration settings.

- Navigate downward and click on the Create subnet yellow button.
_Note, the IPV4 subnet CIDR block that you are configuring must be a sub-network of your VPC CIDR block._
_
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/6mtry1fvskool9eexxcp.png)


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bhonenzgjfpr3csn2qow.png)

- Yes! You have successfully created 2 subnets.


## Step 5: Configure route tables
**1. Create a Route for the private subnet.**

- On your VPC Dashboard, navigate and click Route tables.

- You will be redirected, click the Create route table yellow button.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/vspkc5a1ypf3j1wfssp1.png)
Configure the route table settings.

- Provide a descriptive name to your route table.

- Click the drop-down arrow and select your VPC.

- Navigate downward and click the Create route table yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/d3xpgc7g3fsn36cv8ty5.png)

Yes! you have successfully created your Private route table.

- However, wait! you are not done!!

- Associate this route table with your Private subnet.

- Navigate and click on subnet associations option.

- Locate and click Edit subnet associations option.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/mxvtlzyhwkio2xlvdo29.png)

- Click the check box on Private subnet to select it.

- Navigate down and click save associations


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/qboz79jy4rryfk826vwu.png)

Yes! You have successfully associated the route table with your Private subnet.

- You can also click Route tables option to view it from the Dashboard.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ul2jjco6e4ucoy83fyeg.png)

**2. Create a Route for the public subnet**.

- On your VPC Dashboard, navigate and click Route tables.

- You will be redirected, click the Create route table yellow button.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/rb5xqzna7v16a231k2hx.png)
Configure the route table settings.

- Provide a descriptive name to your route table.

- Click the drop-down arrow and select your VPC.

- Navigate downward and click the Create route table yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/givf4l8e8arzdhylvx46.png)

Yes! you have successfully created your Public route table.

- However, wait! you are not done!!

- Associate this route table with your public subnet.

- Navigate and click on subnet associations option.

- Locate and click Edit subnet associations option.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/pqvrh806q8j908gbtb4b.png)

- Click the check box on Public subnet to select it.

- Navigate down and click save associations

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/wwd8bs2vebasknxz89mi.png)
Yes! You have successfully associated the route table with your Public subnet.

- Add a route to enable internet Access 

- Navigate and click on Routes option.

- Locate and click the Edit routes option .

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/lnbk65fhdw1wqb2qx7ht.png)

- On Route 1, the destination is your IPV4 VPC Address

- Click on Add route to view and edit Route 2.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/kd47xakfhqygtue7txpk.png)

On Route 2, select the 0.0.00/0 IPV4 address.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/uv1upplcueb6w3brhrr0.png)

- Navigate and click the drop-up arrow.

- Select the Internet Gateway

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/aqnkyrxa0aaol86fgl2z.png)

- Click on the drop-down arrow.

- Select and click on your igw-ID to link it.

- Navigate down and click the save changes yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/6s4104o25otx85pmk5dn.png)

Yes! You have successfully defined a route for your public subnet to have access to internet.

- You can also click Route tables option to view it from the Dashboard.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/10vhrc6l157wqak98kyq.png)

## Step 6: Create and Attach a NAT Gateway
**Create an NAT Gateway**

- Navigate to the NAT Gateways section.

- Click on Create NAT gateway.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/jl2ybmxci594eru4l3on.png)



- Provide a descriptive name to your NAT gateway.

- Click the drop down arrow to select the subnet in which to create the NAT Gateway.

- NOTE: NAT Gateways would always need access to internet.

- So, ensure to select the public subnet.

- Click and select public for the connection type.

- Click the drop down arrow and assign elastic IP to the NAT Gateway.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/07vuw7s9g2pphxze7hao.png)

- Configure any Additional settings if needed.

- Navigate down and click Create the NAT Gateway yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/xq85sfksx6zxwpb7f9oj.png)

- Yes! you have successfully created a NAT Gateway.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/c4lugr1b3a5b2kb2simr.png)

**Attach the NAT Gateway to your private-RT**

- On your VPC dashboard, select the Route tables option.

- Click the check box on private subnet to select it.

- You will be redirected.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/cvkxoj0jcqz42ag4c6wh.png)

Now, click on the Route option.
Then locate and click on the Edit routes button by the RHS.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/kevvranrincq9r40lf9v.png)

- On Route 1, the destination is your IPV4 VPC Address

- Click on Add route to view and edit Route 2

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/b99as9hxegub4f2rpse5.png)

- On Route 2, select the 0.0.00/0 IPV4 address.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/spltqo3fop67r8bzajuc.png)

- Navigate and click the drop-up arrow.

- Select the NAT Gateway

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/xj3su78lkpe20sdhctqy.png)

- Click on the drop-down arrow.

- Select and click on your natgw-ID to link it.

- Navigate down and click the save changes yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/dss0u1n03sm6gh1a133k.png)

Yes! You have successfully updated route for your private_RT
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/qihxzlaih2d4pjg405uy.png)

## Step 7: Launch Instances
**1. Launch an Instance in the Private Subnet.**

- Navigate to the EC2 Dashboard.

- On the drop-down menu, click EC2.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/r9l1l0xvxs8p6oyzgokk.png)

- Navigate down and click Launch instance.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/sduk41698w0rfdmqyu5g.png)

- Give a descriptive name to your instance.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/rzpv59uhdpzbdrprbuty.png)

- Choose an Amazon Machine Image(AMI).

- For this guide, select Ubuntu 22.04 (free tier eligible) and keep architecture at 64-bit(x86).

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/3vj8z10h06e0qf9y976u.png)

- Click the drop-down arrow and then choose t2.micro (free tier eligible).

- Click the drop down arrow to select an exiting key pair.

- If there is no exiting key, click Create new key pair, to create a new one. 

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/7l2c5i851z0ccl9sooto.png)

- **Key pair type:**  Select RSA ( supported for Windows instances). 

- **Private Key File format**: Select ".ppk" as it is used with PuTTY. 

- 
Ensure to download the ".ppk" file if you are creating a new key pair.

- This is important for the SSH Agent Forwarding.

- Click the the yellow Create key pair button to create your new key pair.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/8cx3lnsqgy52tmbl0xhv.png)

**Configure the network settings.**

- Click the drop-down arrow and select your VPC.

- Click the drop-down arrow and select the Private subnet.

- Click the drop-down arrow and Disable Auto-assign public IP.

- Provide a name for you security group.

- Describe your security group.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/p9kbq3knu287sk840lct.png)

- **Type**: Click the drop-down arrow and select SSH

- **Source type**: Click the drop-down arrow and select Anywhere for now.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5flsmb610qt5qny7nm7s.png)


- The default 8 GB out of the 30 GB provided by Amazon in their AWS Free Tier is sufficient.

- Configure any advanced settings if needed.

- Select the number of instance to create.

- Review the configuration and click the lunch instance yellow button.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bf0l6gbdatfeohu2n0kn.png)

Yes! you have successfully Launch an instance in the private subnet.

- 

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/hy6sysc37okbf14eie2d.png)

- Navigate down and click on the view instance yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/tmvui2c7fgpe1kh6u6dm.png)

**2. Launch a Bastion Instances in the Public Subnet.**

- Navigate to the EC2 Dashboard.

- Select the instances option

- Click on the Launch Instances yellow button.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/q72mhwr6tq8qgxp1klpn.png)

- Give a descriptive name to your instance.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bzxoz0ra0ly77mktv6cc.png)

- Choose an Amazon Machine Image(AMI).

- For this guide, select Ubuntu 22.04 (free tier eligible) and keep architecture at 64-bit(x86).

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/7410lxivppfg6doedxdm.png)

- Click the drop-down arrow and then choose t2.micro (free tier eligible).

- Click the drop down arrow to select an exiting key pair.

- If there is no exiting key, click Create new key pair, to create a new one.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/i86gnelcxvy4ieg3mnk6.png)

- **Key pair type:** Select RSA ( supported for Windows instances).

- **Private Key File format**: Select ".ppk" as it is used with PuTTY.

- Ensure to download the ".ppk" file if you are creating a new key pair.

- This is important for the SSH Agent Forwarding.

- Click the the yellow Create key pair button to create your new key pair.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5ys378n862t394pdtexd.png)

**Configure the network settings**

- Click the drop-down arrow and select your VPC.

- Click the drop-down arrow and select the Public subnet.

- Click the drop-down arrow and Enable Auto-assign public IP.

- Provide a name for you security groups.

- Describe your security group.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/f5rvkafeae2btfrgih43.png)

- Ensure the security group allows SSH access (port 22).

- Select Anywhere for Source type.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ihuuaau2y9wo6qtd5d3j.png)

- The default 8 GB out of the 30 GB provided by Amazon in their free tier is sufficient.

- Configure any advanced settings if needed.

- Select the number of instance to create.

- Review the configuration and click Launch Instance.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9b8pd6tvs5qotqgh47ji.png)

- Yes! here you go, you have successfully Launch Bastion instance in the Public subnet.

- You can also click the Instances option to view it in EC2 Dashboard.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ae05jkngwhd1swc4ce98.png)


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/wmbo1c3pj9bjpta7rbhe.png)

Now, modified the security group rules for the private-instance-SG.

- Add a rule that allows SSH access only from the Bastion Host.
  
- Click the check box on Private-instance to select it.

- Navigate down and click on security.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9q4bx1bsm560gs783ehm.png)

- Now, click on the inbound rules

- Then locate and click on the Edit inbound rules button by the RHS.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/azr0k45enntn51dor9wa.png)

- For type, click on the drop down arrow and select ssh.

- For source, click on the drop down arrow and select custom.
 

- Then click on the empty search button and select your bastion host security group.
 

- Navigate down and click the save rules

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/2nr0cgkms4kp9mhezwed.png)
Yes! you have successfully modified the inbound security group rules on private-instance-SG 

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/uovru32t4pda25mj40hl.png)

## Step 8: Access Private Subnet Resources via the Bastion Host Using PuTTY
**Set Up SSH Agent Forwarding**

- Open Pageant (PuTTY Authentication Agent).
 
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/sl8m42452o8lbs3nypns.png)

- Click on the Add key button to select your .ppk private keys.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/wpwl5mqnnh1mswdl83tj.png)
- Select and load your .ppk private key into Pageant.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/xo4caaid0jfihh9ebjw1.png)

Connect to the Bastion Host
On your windows machine, Open PuTTY

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/yqub5o67z0gdhh5bqz7y.png)


- In the Session section, enter the Public IP of your Bastion Host.


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9vc9uz0xbxc27avdb34k.png)



- Under Connection > click SSH > and then click Auth.

- Ensure you enable Allow agent forwarding by clicking the check box.

- Click Open to connect to the Bastion Host.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bghppr3yefb6tno61jwl.png)


To continue the connection, click Accept.
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5l09spje8be2iy61w3hb.png)
-
- When Logged in, ensure to specify the user.

- For instance, mine is ubuntu

- You may ping google.com to verify whether the bastion host has internet access
![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/fu8wc83u6ongxgfdxht9.png)

- Once connected to the Bastion Host, you can SSH into the private instance using its Private IP Address.

![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ixqy21mx8go1uwgt4et5.png)
To access the private instances follow the command structure below:

```
ssh ec2-user@<Private_IP_of_Private_Instance>

```


![Image description](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/knsjvnzerkmrqv3mvzxh.png)

## Conclusion
By following this guide, you can create a secure environment using a Bastion Host to access resources in a private subnet within a VPC, leveraging SSH Agent Forwarding with PuTTY. This method allows you to connect to private instances without the need to copy and paste private keys, thereby minimizing the risk of exposing sensitive information to potential threats. It provides a security measure for managing access to your AWS infrastructure while maintaining efficient and secure workflows.
